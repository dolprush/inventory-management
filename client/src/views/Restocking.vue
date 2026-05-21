<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Review inventory shortfalls and place restocking orders within your available budget</p>
    </div>

    <div v-if="orderSuccess" class="success-banner">
      <span>Order <strong>{{ lastOrderNumber }}</strong> placed successfully — expected delivery in 7 days.</span>
      <button class="dismiss-btn" @click="orderSuccess = false">Dismiss</button>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget slider -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
          <span class="budget-display">${{ budget.toLocaleString() }}</span>
        </div>
        <div class="slider-wrap">
          <input
            type="range"
            class="budget-slider"
            :min="5000"
            :max="100000"
            :step="1000"
            v-model.number="budget"
          />
          <div class="slider-labels">
            <span>$5,000</span>
            <span>$100,000</span>
          </div>
        </div>
        <div class="budget-bar-wrap">
          <div class="budget-track">
            <div
              class="budget-fill"
              :class="{ 'fill-over': selectedTotal > budget }"
              :style="{ width: Math.min(100, (selectedTotal / budget) * 100) + '%' }"
            ></div>
          </div>
          <div class="budget-meta">
            <span :class="['budget-used', { over: selectedTotal > budget }]">
              ${{ Math.round(selectedTotal).toLocaleString() }} selected
            </span>
            <span :class="['budget-remaining', { over: selectedTotal > budget }]">
              {{
                selectedTotal > budget
                  ? 'Over budget by $' + Math.round(selectedTotal - budget).toLocaleString()
                  : '$' + Math.round(budget - selectedTotal).toLocaleString() + ' remaining'
              }}
            </span>
          </div>
        </div>
      </div>

      <!-- Recommendations table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Items Needing Restock ({{ recommendations.length }})</h3>
          <span class="selection-count">{{ selectedSkus.size }} of {{ recommendations.length }} selected</span>
        </div>

        <div v-if="recommendations.length === 0" class="loading">
          All inventory items are above their reorder points — no restocking needed.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-check">
                  <input type="checkbox" :checked="allSelected" @change="toggleAll" />
                </th>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Category</th>
                <th>Warehouse</th>
                <th class="col-num">On Hand</th>
                <th class="col-num">Reorder Point</th>
                <th class="col-num">Urgency</th>
                <th class="col-num">Qty to Order</th>
                <th class="col-num">Unit Cost</th>
                <th class="col-num">Total Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.sku"
                :class="{ 'row-selected': selectedSkus.has(item.sku) }"
                style="cursor: pointer"
                @click="toggleItem(item.sku)"
              >
                <td class="col-check" @click.stop>
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.sku)"
                    @change="toggleItem(item.sku)"
                  />
                </td>
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>{{ item.category }}</td>
                <td>{{ item.warehouse }}</td>
                <td class="col-num">{{ item.current_stock.toLocaleString() }}</td>
                <td class="col-num">{{ item.reorder_point.toLocaleString() }}</td>
                <td class="col-num">
                  <span :class="['badge', urgencyClass(item.urgency_score)]">
                    {{ urgencyLabel(item.urgency_score) }}
                  </span>
                </td>
                <td class="col-num">{{ item.quantity_to_order.toLocaleString() }}</td>
                <td class="col-num">${{ item.unit_cost.toLocaleString() }}</td>
                <td class="col-num"><strong>${{ item.total_cost.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Order summary / place order -->
      <div v-if="recommendations.length > 0" class="card order-footer">
        <div class="footer-row">
          <div class="footer-stats">
            <div class="footer-stat">
              <span class="stat-label">Items Selected</span>
              <span class="stat-value">{{ selectedSkus.size }}</span>
            </div>
            <div class="footer-stat">
              <span class="stat-label">Order Total</span>
              <span class="stat-value" :class="{ 'text-danger': selectedTotal > budget }">
                ${{ Math.round(selectedTotal).toLocaleString() }}
              </span>
            </div>
            <div class="footer-stat">
              <span class="stat-label">Budget</span>
              <span class="stat-value">${{ budget.toLocaleString() }}</span>
            </div>
            <div class="footer-stat">
              <span class="stat-label">Lead Time</span>
              <span class="stat-value">7 days</span>
            </div>
          </div>
          <button
            class="place-order-btn"
            :disabled="selectedSkus.size === 0 || selectedTotal > budget || placing"
            @click="placeOrder"
          >
            {{ placing ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>
        <p v-if="selectedTotal > budget" class="over-budget-msg">
          Selected items exceed your budget. Deselect items or increase the budget slider.
        </p>
        <p v-else-if="selectedSkus.size === 0" class="over-budget-msg">
          Select at least one item to place an order.
        </p>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const recommendations = ref([])
    const budget = ref(50000)
    const selectedSkus = ref(new Set())
    const placing = ref(false)
    const orderSuccess = ref(false)
    const lastOrderNumber = ref('')

    // Greedy allocation: walk items in urgency order, add each that fits within remaining budget
    const budgetRecommendedSkus = computed(() => {
      let remaining = budget.value
      const result = new Set()
      for (const item of recommendations.value) {
        if (item.total_cost <= remaining) {
          result.add(item.sku)
          remaining -= item.total_cost
        }
      }
      return result
    })

    const selectedTotal = computed(() =>
      recommendations.value
        .filter(item => selectedSkus.value.has(item.sku))
        .reduce((sum, item) => sum + item.total_cost, 0)
    )

    const allSelected = computed(() =>
      recommendations.value.length > 0 &&
      recommendations.value.every(item => selectedSkus.value.has(item.sku))
    )

    // Reset selection to budget-based recommendation whenever the slider moves
    watch(budget, () => {
      selectedSkus.value = new Set(budgetRecommendedSkus.value)
    })

    const toggleItem = (sku) => {
      const next = new Set(selectedSkus.value)
      next.has(sku) ? next.delete(sku) : next.add(sku)
      selectedSkus.value = next
    }

    const toggleAll = () => {
      selectedSkus.value = allSelected.value
        ? new Set()
        : new Set(recommendations.value.map(i => i.sku))
    }

    // Map urgency score (units below reorder point) to badge severity
    const urgencyClass = (score) => {
      if (score >= 20) return 'danger'
      if (score >= 10) return 'warning'
      return 'info'
    }

    const urgencyLabel = (score) => {
      if (score >= 20) return 'High'
      if (score >= 10) return 'Medium'
      return 'Low'
    }

    const loadRecommendations = async () => {
      try {
        loading.value = true
        error.value = null
        recommendations.value = await api.getRestockingRecommendations()
        selectedSkus.value = new Set(budgetRecommendedSkus.value)
      } catch (err) {
        error.value = 'Failed to load recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedSkus.value.size === 0 || selectedTotal.value > budget.value) return
      try {
        placing.value = true
        const items = recommendations.value
          .filter(item => selectedSkus.value.has(item.sku))
          .map(item => ({
            sku: item.sku,
            name: item.name,
            category: item.category,
            quantity: item.quantity_to_order,
            unit_cost: item.unit_cost,
            total_cost: item.total_cost,
          }))
        const order = await api.placeRestockingOrder({ items })
        lastOrderNumber.value = order.order_number
        orderSuccess.value = true
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        placing.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      loading, error, recommendations, budget, selectedSkus,
      placing, orderSuccess, lastOrderNumber,
      selectedTotal, allSelected,
      toggleItem, toggleAll, urgencyClass, urgencyLabel, placeOrder,
    }
  }
}
</script>

<style scoped>
.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.slider-wrap {
  padding: 0.5rem 0 0;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.375rem;
}

.budget-bar-wrap {
  margin-top: 1rem;
}

.budget-track {
  height: 8px;
  background: #f1f5f9;
  border-radius: 4px;
  overflow: hidden;
}

.budget-fill {
  height: 100%;
  background: #22c55e;
  border-radius: 4px;
  transition: width 0.15s ease, background 0.15s ease;
}

.budget-fill.fill-over {
  background: #ef4444;
}

.budget-meta {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.813rem;
}

.budget-used { color: #475569; font-weight: 600; }
.budget-used.over { color: #dc2626; }
.budget-remaining { color: #64748b; }
.budget-remaining.over { color: #dc2626; }

.selection-count {
  font-size: 0.875rem;
  color: #64748b;
}

.col-check { width: 40px; }
.col-num   { text-align: right; }

.row-selected { background: #f0f9ff; }
.row-selected:hover { background: #e0f2fe !important; }

.order-footer {
  margin-top: 0;
}

.footer-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.footer-stats {
  display: flex;
  gap: 2.5rem;
  flex-wrap: wrap;
}

.footer-stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #64748b;
}

.stat-value {
  font-size: 1.375rem;
  font-weight: 700;
  color: #0f172a;
}

.text-danger { color: #dc2626; }

.place-order-btn {
  padding: 0.75rem 2rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
  white-space: nowrap;
}

.place-order-btn:hover:not(:disabled) { background: #1d4ed8; }

.place-order-btn:disabled {
  background: #cbd5e1;
  color: #94a3b8;
  cursor: not-allowed;
}

.over-budget-msg {
  margin-top: 0.75rem;
  font-size: 0.813rem;
  color: #dc2626;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 0.938rem;
}

.dismiss-btn {
  background: none;
  border: 1px solid #6ee7b7;
  border-radius: 4px;
  padding: 0.25rem 0.75rem;
  color: #065f46;
  cursor: pointer;
  font-size: 0.813rem;
  white-space: nowrap;
  margin-left: 1rem;
}

.dismiss-btn:hover { background: #a7f3d0; }
</style>
