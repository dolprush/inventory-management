<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen && backlogItem" class="modal-overlay" @click="close">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">
              {{ mode === 'view' ? 'Purchase Order Details' : 'Create Purchase Order' }}
            </h3>
            <button class="close-button" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <!-- Backlog item context -->
            <div class="context-banner">
              <div class="context-label">Item</div>
              <div class="context-value">{{ backlogItem.item_name }}</div>
              <div class="context-label">SKU</div>
              <div class="context-value mono">{{ backlogItem.item_sku }}</div>
              <div class="context-label">Qty Needed</div>
              <div class="context-value">{{ backlogItem.quantity_needed }} units</div>
            </div>

            <!-- View mode: show existing PO -->
            <div v-if="mode === 'view'">
              <div v-if="loadingPO" class="loading">Loading purchase order...</div>
              <div v-else-if="poError" class="error">{{ poError }}</div>
              <div v-else-if="existingPO" class="info-grid">
                <div class="info-item">
                  <div class="info-label">Supplier</div>
                  <div class="info-value">{{ existingPO.supplier_name }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Quantity</div>
                  <div class="info-value">{{ existingPO.quantity }} units</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Unit Cost</div>
                  <div class="info-value">${{ existingPO.unit_cost.toLocaleString() }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Total Cost</div>
                  <div class="info-value">${{ (existingPO.quantity * existingPO.unit_cost).toLocaleString() }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Expected Delivery</div>
                  <div class="info-value">{{ existingPO.expected_delivery_date }}</div>
                </div>
                <div class="info-item">
                  <div class="info-label">Status</div>
                  <div class="info-value">
                    <span class="badge info">{{ existingPO.status }}</span>
                  </div>
                </div>
                <div v-if="existingPO.notes" class="info-item full-width">
                  <div class="info-label">Notes</div>
                  <div class="info-value">{{ existingPO.notes }}</div>
                </div>
              </div>
            </div>

            <!-- Create mode: form -->
            <form v-else @submit.prevent="submitPO" class="po-form">
              <div class="form-row">
                <label class="form-label" for="supplier">Supplier Name</label>
                <input
                  id="supplier"
                  v-model="form.supplier_name"
                  type="text"
                  class="form-input"
                  placeholder="Enter supplier name"
                  required
                />
              </div>

              <div class="form-row two-col">
                <div>
                  <label class="form-label" for="quantity">Quantity</label>
                  <input
                    id="quantity"
                    v-model.number="form.quantity"
                    type="number"
                    class="form-input"
                    min="1"
                    required
                  />
                </div>
                <div>
                  <label class="form-label" for="unit-cost">Unit Cost ($)</label>
                  <input
                    id="unit-cost"
                    v-model.number="form.unit_cost"
                    type="number"
                    class="form-input"
                    min="0"
                    step="0.01"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <label class="form-label" for="delivery-date">Expected Delivery Date</label>
                <input
                  id="delivery-date"
                  v-model="form.expected_delivery_date"
                  type="date"
                  class="form-input"
                  required
                />
              </div>

              <div class="form-row">
                <label class="form-label" for="notes">Notes (optional)</label>
                <textarea
                  id="notes"
                  v-model="form.notes"
                  class="form-input form-textarea"
                  placeholder="Additional notes..."
                  rows="3"
                />
              </div>

              <!-- Total cost preview -->
              <div v-if="form.quantity && form.unit_cost" class="total-preview">
                <span class="total-label">Estimated Total</span>
                <span class="total-value">${{ (form.quantity * form.unit_cost).toLocaleString() }}</span>
              </div>

              <div v-if="submitError" class="error">{{ submitError }}</div>
            </form>
          </div>

          <div class="modal-footer">
            <button class="btn-secondary" @click="close">
              {{ mode === 'view' ? 'Close' : 'Cancel' }}
            </button>
            <button
              v-if="mode === 'create'"
              class="btn-primary"
              :disabled="submitting"
              @click="submitPO"
            >
              {{ submitting ? 'Submitting...' : 'Create Purchase Order' }}
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script>
import { ref, watch } from 'vue'
import { api } from '../api'

export default {
  name: 'PurchaseOrderModal',
  props: {
    isOpen: { type: Boolean, default: false },
    backlogItem: { type: Object, default: null },
    // mode is 'create' or 'view'
    mode: { type: String, default: 'create' }
  },
  emits: ['close', 'po-created'],
  setup(props, { emit }) {
    const form = ref({
      supplier_name: '',
      quantity: 0,
      unit_cost: 0,
      expected_delivery_date: '',
      notes: ''
    })
    const submitting = ref(false)
    const submitError = ref(null)
    const existingPO = ref(null)
    const loadingPO = ref(false)
    const poError = ref(null)

    const resetForm = () => {
      // Pre-fill quantity from backlog item when available
      form.value = {
        supplier_name: '',
        quantity: props.backlogItem?.quantity_needed ?? 0,
        unit_cost: 0,
        expected_delivery_date: '',
        notes: ''
      }
      submitError.value = null
    }

    const loadExistingPO = async () => {
      if (!props.backlogItem) return
      try {
        loadingPO.value = true
        poError.value = null
        existingPO.value = await api.getPurchaseOrderByBacklogItem(props.backlogItem.id)
      } catch (err) {
        poError.value = 'Failed to load purchase order: ' + err.message
      } finally {
        loadingPO.value = false
      }
    }

    // When the modal opens, either reset the form (create) or load the existing PO (view)
    watch(() => props.isOpen, (open) => {
      if (open) {
        if (props.mode === 'create') {
          resetForm()
        } else {
          loadExistingPO()
        }
      }
    })

    const close = () => emit('close')

    const submitPO = async () => {
      if (!form.value.supplier_name.trim() || !form.value.quantity || !form.value.unit_cost || !form.value.expected_delivery_date) return
      try {
        submitting.value = true
        submitError.value = null
        const po = await api.createPurchaseOrder({
          backlog_item_id: props.backlogItem.id,
          supplier_name: form.value.supplier_name.trim(),
          quantity: form.value.quantity,
          unit_cost: form.value.unit_cost,
          expected_delivery_date: form.value.expected_delivery_date,
          notes: form.value.notes || undefined
        })
        emit('po-created', po)
      } catch (err) {
        submitError.value = 'Failed to create purchase order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    return {
      form, submitting, submitError,
      existingPO, loadingPO, poError,
      close, submitPO
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
}

.modal-container {
  background: white;
  border-radius: 12px;
  width: 100%;
  max-width: 520px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
  max-height: 90vh;
  overflow: hidden;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
  flex-shrink: 0;
}

.modal-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

.close-button {
  background: none;
  border: none;
  cursor: pointer;
  color: #64748b;
  padding: 0.25rem;
  border-radius: 4px;
  display: flex;
  align-items: center;
}
.close-button:hover { color: #0f172a; background: #f1f5f9; }

.modal-body {
  padding: 1.25rem 1.5rem;
  overflow-y: auto;
  flex: 1;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  padding: 1rem 1.5rem;
  border-top: 1px solid #e2e8f0;
  flex-shrink: 0;
}

/* Context banner showing the backlog item */
.context-banner {
  display: grid;
  grid-template-columns: auto 1fr auto 1fr auto 1fr;
  gap: 0.25rem 0.75rem;
  align-items: center;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.75rem 1rem;
  margin-bottom: 1.25rem;
  font-size: 0.813rem;
}

.context-label {
  color: #64748b;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  font-size: 0.75rem;
}

.context-value {
  color: #0f172a;
  font-weight: 500;
}

.context-value.mono { font-family: monospace; }

/* Info grid for view mode */
.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.info-item { display: flex; flex-direction: column; gap: 0.25rem; }
.info-item.full-width { grid-column: 1 / -1; }
.info-label { font-size: 0.75rem; font-weight: 600; color: #64748b; text-transform: uppercase; letter-spacing: 0.04em; }
.info-value { font-size: 0.938rem; color: #0f172a; font-weight: 500; }

/* Form */
.po-form { display: flex; flex-direction: column; gap: 1rem; }

.form-row { display: flex; flex-direction: column; gap: 0.375rem; }
.form-row.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }

.form-label { font-size: 0.813rem; font-weight: 600; color: #374151; }

.form-input {
  border: 1px solid #d1d5db;
  border-radius: 6px;
  padding: 0.5rem 0.75rem;
  font-size: 0.875rem;
  color: #0f172a;
  outline: none;
  transition: border-color 0.15s;
  width: 100%;
}
.form-input:focus { border-color: #2563eb; box-shadow: 0 0 0 3px rgba(37,99,235,0.1); }
.form-textarea { resize: vertical; min-height: 72px; }

.total-preview {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  border-radius: 8px;
  padding: 0.75rem 1rem;
}
.total-label { font-size: 0.813rem; font-weight: 600; color: #1d4ed8; }
.total-value { font-size: 1.125rem; font-weight: 700; color: #1d4ed8; }

/* Buttons */
.btn-secondary {
  padding: 0.5rem 1.25rem;
  background: white;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #374151;
  cursor: pointer;
}
.btn-secondary:hover { background: #f9fafb; }

.btn-primary {
  padding: 0.5rem 1.25rem;
  background: #2563eb;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  color: white;
  cursor: pointer;
}
.btn-primary:hover:not(:disabled) { background: #1d4ed8; }
.btn-primary:disabled { background: #cbd5e1; color: #94a3b8; cursor: not-allowed; }

.loading { text-align: center; padding: 2rem; color: #64748b; }
.error { background: #fef2f2; border: 1px solid #fecaca; color: #991b1b; padding: 0.75rem 1rem; border-radius: 6px; font-size: 0.875rem; }

.badge { display: inline-block; padding: 0.25rem 0.625rem; border-radius: 4px; font-size: 0.75rem; font-weight: 600; }
.badge.info { background: #dbeafe; color: #1e40af; }

/* Transition */
.modal-enter-active, .modal-leave-active { transition: opacity 0.2s ease; }
.modal-enter-from, .modal-leave-to { opacity: 0; }
</style>
