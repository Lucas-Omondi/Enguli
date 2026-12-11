<template>
  <div class="storage-model-page">
    <!-- Header Section -->
    <div class="page-header">
      <div>
        <h1 class="page-title">Lab Bucket Volumetric Model</h1>
        <p class="page-subtitle">Bench-scale sand storage calculation using live 0.37 m datum telemetry and bucket geometry.</p>
      </div>

      <!-- Station Selector -->
      <div class="station-select-group">
        <label for="stationSelect" class="select-label">Select Station:</label>
        <select
            id="stationSelect"
            v-model="selectedStationId"
            @change="runModelCalculation"
            class="station-select"
            :disabled="isLoadingStations"
        >
          <option v-for="st in stations" :key="st.id" :value="st.id">
            {{ st.station_code }} - {{ st.station_name }}
          </option>
        </select>
      </div>
    </div>

    <!-- Main Grid: Parameters on Left, Volumetric Output on Right -->
    <div class="model-grid">
      <!-- Left Column: Bucket Geometry & Sand Inputs -->
      <div class="card parameters-card">
        <div class="card-header">
          <div class="header-icon-badge">
            <i class="pi pi-sliders-h"></i>
          </div>
          <div>
            <h2 class="card-title">Bucket & Sand Parameters</h2>
            <span class="card-desc">Enter test bucket dimensions, sand depth, and specific yield</span>
          </div>
        </div>

        <form @submit.prevent="runModelCalculation" class="parameters-form">
          <div class="form-field">
            <label class="field-label">
              <span>Container Shape</span>
              <span class="unit-pill">Geometry</span>
            </label>
            <select v-model="params.shape" @change="runModelCalculation" class="num-input">
              <option value="cylinder">Cylindrical Bucket</option>
              <option value="rectangular">Rectangular Tank / Tub</option>
            </select>
          </div>

          <div v-if="params.shape === 'cylinder'" class="input-row">
            <div class="form-field">
              <label class="field-label">
                <span>Bucket Diameter (d)</span>
                <span class="unit-pill">cm</span>
              </label>
              <input
                  v-model.number="params.diameter_cm"
                  type="number"
                  step="0.5"
                  min="1"
                  class="num-input"
                  required
              />
              <span class="field-hint">Inner diameter of cylindrical bucket</span>
            </div>

            <div class="form-field">
              <label class="field-label">
                <span>Sand Layer Depth (h_sand)</span>
                <span class="unit-pill">cm</span>
              </label>
              <input
                  v-model.number="params.sand_depth_cm"
                  type="number"
                  step="0.5"
                  min="0.5"
                  max="37"
                  class="num-input"
                  required
              />
              <span class="field-hint">Height of sand bed inside bucket (max 37 cm)</span>
            </div>
          </div>

          <div v-else class="input-row">
            <div class="form-field">
              <label class="field-label">
                <span>Length (L)</span>
                <span class="unit-pill">cm</span>
              </label>
              <input
                  v-model.number="params.length_cm"
                  type="number"
                  step="0.5"
                  min="1"
                  class="num-input"
                  required
              />
            </div>

            <div class="form-field">
              <label class="field-label">
                <span>Width (W)</span>
                <span class="unit-pill">cm</span>
              </label>
              <input
                  v-model.number="params.width_cm"
                  type="number"
                  step="0.5"
                  min="1"
                  class="num-input"
                  required
              />
            </div>

            <div class="form-field">
              <label class="field-label">
                <span>Sand Layer Depth (h_sand)</span>
                <span class="unit-pill">cm</span>
              </label>
              <input
                  v-model.number="params.sand_depth_cm"
                  type="number"
                  step="0.5"
                  min="0.5"
                  max="37"
                  class="num-input"
                  required
              />
              <span class="field-hint">Height of sand bed inside tank</span>
            </div>
          </div>

          <div class="input-row">
            <div class="form-field">
              <label class="field-label">
                <span>Specific Yield (S_y)</span>
                <span class="unit-pill">Ratio</span>
              </label>
              <input
                  v-model.number="params.specific_yield"
                  type="number"
                  step="0.01"
                  min="0.01"
                  max="0.90"
                  class="num-input"
                  required
              />
              <span class="field-hint">Drainable fraction of sand (~0.25 - 0.35)</span>
            </div>

            <div class="form-field">
              <label class="field-label">
                <span>Sand Specific Gravity (G_s)</span>
                <span class="unit-pill">Optional</span>
              </label>
              <input
                  v-model.number="params.specific_gravity"
                  type="number"
                  step="0.01"
                  min="1.50"
                  max="3.50"
                  class="num-input"
              />
              <span class="field-hint">Grain specific gravity (~2.65 for quartz sand)</span>
            </div>
          </div>

          <button type="submit" class="submit-calc-btn" :disabled="isCalculating">
            <i v-if="isCalculating" class="pi pi-spin pi-spinner"></i>
            <i v-else class="pi pi-calculator"></i>
            <span>{{ isCalculating ? 'Calculating Volume...' : 'Calculate Bucket Volume' }}</span>
          </button>
        </form>
      </div>

      <!-- Right Column: Volumetric Results & Storage Bar -->
      <div class="results-column">
        <div class="card gauge-card">
          <div class="card-header">
            <div class="header-icon-badge water-badge">
              <i class="pi pi-database"></i>
            </div>
            <div>
              <h2 class="card-title">Live Bucket Water Volume</h2>
              <span class="card-desc">Computed from latest telemetry water height (0.37 m - D)</span>
            </div>
          </div>

          <div v-if="results" class="gauge-content">
            <div class="storage-bar-wrapper">
              <div class="storage-bar-labels">
                <span class="storage-percent-num">{{ results.percentage_full }}%</span>
                <span class="storage-status-text">
                  {{ results.percentage_full > 50 ? 'High Saturation' : results.percentage_full > 25 ? 'Partial Saturation' : 'Low Saturation' }}
                </span>
              </div>
              <div class="storage-progress-track">
                <div
                    class="storage-progress-fill"
                    :style="{ width: `${Math.min(100, Math.max(0, results.percentage_full))}%` }"
                    :class="{
                    'fill-high': results.percentage_full >= 50,
                    'fill-medium': results.percentage_full >= 25 && results.percentage_full < 50,
                    'fill-low': results.percentage_full < 25
                  }"
                ></div>
              </div>
            </div>

            <div class="metrics-summary-grid">
              <div class="metric-pill-box">
                <span class="metric-lbl">Extractable Water</span>
                <span class="metric-val">{{ results.extractable_liters }} <small>L</small></span>
                <span class="metric-sub">{{ results.extractable_ml }} mL ({{ results.extractable_m3 }} m³)</span>
              </div>

              <div class="metric-pill-box">
                <span class="metric-lbl">Max Drainable Capacity</span>
                <span class="metric-val accent-val">{{ results.max_drainable_liters }} <small>L</small></span>
                <span class="metric-sub">Full sand depth drainable water</span>
              </div>

              <div class="metric-pill-box">
                <span class="metric-lbl">Measured Water Height</span>
                <span class="metric-val">{{ formatMetricLength(results.water_height_m) }}</span>
                <span class="metric-sub">From latest telemetry reading</span>
              </div>

              <div class="metric-pill-box">
                <span class="metric-lbl">Saturated Sand Depth</span>
                <span class="metric-val">{{ formatMetricLength(results.saturated_depth_m) }}</span>
                <span class="metric-sub">Clamped to sand bed height</span>
              </div>
            </div>

            <div class="formula-box">
              <span class="formula-title">Lab Extractable Volume Formula</span>
              <code>V_extractable = Area_base × h_saturated × S_y</code>
              <span class="formula-meta">
                Base Area: <strong>{{ results.base_area_cm2 }} cm²</strong> | Sand Volume: <strong>{{ results.sand_volume_liters }} L</strong>
              </span>
            </div>
          </div>

          <div v-else class="empty-state">
            <i class="pi pi-spin pi-spinner text-2xl text-stone-400"></i>
            <span>Loading station telemetry...</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue';
import api from '../api';
import { formatMetricLength } from '../composables/useStationStatus';

const stations = ref([]);
const selectedStationId = ref(null);
const isLoadingStations = ref(true);
const isCalculating = ref(false);

const params = reactive({
  shape: 'cylinder',
  diameter_cm: 30,
  length_cm: 40,
  width_cm: 30,
  sand_depth_cm: 25,
  specific_yield: 0.28,
  specific_gravity: 2.65
});

const results = ref(null);

const fetchStations = async () => {
  isLoadingStations.value = true;
  try {
    const response = await api.getStations();
    stations.value = response.data.results || response.data || [];
    if (stations.value.length > 0) {
      selectedStationId.value = stations.value[0].id;
      await runModelCalculation();
    }
  } catch (error) {
    console.error('Failed to load stations for lab bucket model:', error);
  } finally {
    isLoadingStations.value = false;
  }
};

const getLatestWaterHeightMeters = async (stationId) => {
  const response = await api.getStationAnalytics(stationId);
  const data = response.data;
  const logs = data?.results || (Array.isArray(data) ? data : []);
  if (logs.length > 0 && logs[0].water_level !== null && logs[0].water_level !== undefined) {
    return Math.max(0, Number(logs[0].water_level));
  }
  return 0;
};

const runModelCalculation = async () => {
  if (!selectedStationId.value) return;
  isCalculating.value = true;
  try {
    const waterHeightM = await getLatestWaterHeightMeters(selectedStationId.value);
    const sandDepthM = Math.max(0, Number(params.sand_depth_cm) / 100);
    const sy = Math.max(0, Number(params.specific_yield) || 0);

    const baseAreaM2 =
        params.shape === 'cylinder'
            ? Math.PI * Math.pow(Number(params.diameter_cm) / 200, 2)
            : (Number(params.length_cm) / 100) * (Number(params.width_cm) / 100);

    const saturatedDepthM = Math.max(0, Math.min(sandDepthM, waterHeightM));
    const sandVolumeM3 = baseAreaM2 * sandDepthM;
    const maxDrainableM3 = sandVolumeM3 * sy;
    const extractableM3 = baseAreaM2 * saturatedDepthM * sy;

    const percentageFull =
        maxDrainableM3 > 0 ? Number(((extractableM3 / maxDrainableM3) * 100).toFixed(1)) : 0;

    results.value = {
      water_height_m: waterHeightM,
      saturated_depth_m: saturatedDepthM,
      base_area_cm2: (baseAreaM2 * 10000).toFixed(1),
      sand_volume_liters: (sandVolumeM3 * 1000).toFixed(2),
      max_drainable_liters: (maxDrainableM3 * 1000).toFixed(2),
      extractable_liters: (extractableM3 * 1000).toFixed(2),
      extractable_ml: (extractableM3 * 1000000).toFixed(0),
      extractable_m3: extractableM3.toFixed(5),
      percentage_full: percentageFull
    };
  } catch (error) {
    console.error('Lab bucket volume calculation failed:', error);
  } finally {
    isCalculating.value = false;
  }
};

onMounted(() => {
  fetchStations();
});
</script>

<style scoped>
.storage-model-page {
  padding: 1.5rem;
  max-width: 1300px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
}

.page-title {
  font-size: 1.35rem;
  font-weight: 700;
  color: #292524;
  margin: 0;
}

.page-subtitle {
  font-size: 0.82rem;
  color: #78716c;
  margin-top: 0.25rem;
}

.station-select-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.select-label {
  font-size: 0.78rem;
  font-weight: 600;
  color: #57534e;
}

.station-select {
  padding: 0.45rem 0.85rem;
  border-radius: 8px;
  border: 1px solid #ded9d2;
  background-color: #fcfbf9;
  font-size: 0.82rem;
  font-weight: 600;
  color: #292524;
  cursor: pointer;
  outline: none;
}

.model-grid {
  display: grid;
  grid-template-columns: 1fr 1.25fr;
  gap: 1.25rem;
}

@media (max-width: 1024px) {
  .model-grid {
    grid-template-columns: 1fr;
  }
}

.card {
  background-color: #fbfaf8;
  border: 1px solid #e7e3dc;
  border-radius: 12px;
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  border-bottom: 1px solid #eeeae4;
  padding-bottom: 0.85rem;
}

.header-icon-badge {
  width: 34px;
  height: 34px;
  border-radius: 8px;
  background-color: #eeeae4;
  color: #57534e;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.95rem;
}

.water-badge {
  background-color: #e5ede8;
  color: #385a50;
}

.card-title {
  font-size: 0.96rem;
  font-weight: 700;
  color: #292524;
  margin: 0;
}

.card-desc {
  font-size: 0.72rem;
  color: #8c857b;
}

.parameters-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.input-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.85rem;
}

.form-field {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.field-label {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 0.76rem;
  font-weight: 600;
  color: #44403c;
}

.unit-pill {
  font-size: 0.65rem;
  font-weight: 600;
  background-color: #eeeae4;
  color: #78716c;
  padding: 0.1rem 0.4rem;
  border-radius: 4px;
}

.num-input {
  padding: 0.5rem 0.65rem;
  border-radius: 6px;
  border: 1px solid #ded9d2;
  background-color: #ffffff;
  font-size: 0.85rem;
  font-weight: 600;
  color: #292524;
  outline: none;
}

.num-input:focus {
  border-color: #52796f;
}

.field-hint {
  font-size: 0.66rem;
  color: #a8a29e;
}

.submit-calc-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.65rem;
  background-color: #52796f;
  color: #fdfdfc;
  border: none;
  border-radius: 8px;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.15s ease;
  margin-top: 0.5rem;
}

.submit-calc-btn:hover {
  background-color: #436b5f;
}

.submit-calc-btn:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.gauge-content {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.storage-bar-wrapper {
  background-color: #f5f3ef;
  border: 1px solid #e7e3dc;
  border-radius: 10px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.storage-bar-labels {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
}

.storage-percent-num {
  font-size: 1.85rem;
  font-weight: 800;
  color: #292524;
  line-height: 1;
}

.storage-status-text {
  font-size: 0.78rem;
  font-weight: 600;
  color: #52796f;
}

.storage-progress-track {
  width: 100%;
  height: 12px;
  background-color: #ded9d2;
  border-radius: 9999px;
  overflow: hidden;
}

.storage-progress-fill {
  height: 100%;
  border-radius: 9999px;
  transition: width 0.4s ease;
}

.fill-high {
  background-color: #52796f;
}

.fill-medium {
  background-color: #d97706;
}

.fill-low {
  background-color: #dc2626;
}

.metrics-summary-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.75rem;
}

.metric-pill-box {
  background-color: #fcfbf9;
  border: 1px solid #e7e3dc;
  border-radius: 8px;
  padding: 0.75rem 0.85rem;
  display: flex;
  flex-direction: column;
}

.metric-lbl {
  font-size: 0.68rem;
  font-weight: 600;
  color: #8c857b;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.metric-val {
  font-size: 1.25rem;
  font-weight: 700;
  color: #292524;
  margin: 0.15rem 0;
}

.metric-val small {
  font-size: 0.72rem;
  font-weight: 500;
  color: #78716c;
}

.accent-val {
  color: #385a50;
}

.metric-sub {
  font-size: 0.66rem;
  color: #a8a29e;
}

.formula-box {
  background-color: #eeeae4;
  border-radius: 8px;
  padding: 0.75rem 0.9rem;
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.formula-title {
  font-size: 0.68rem;
  font-weight: 700;
  color: #78716c;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.formula-box code {
  font-family: monospace;
  font-size: 0.78rem;
  font-weight: 600;
  color: #383533;
}

.formula-meta {
  font-size: 0.72rem;
  color: #57534e;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3rem 1rem;
  gap: 0.5rem;
  color: #8c857b;
}
/* Mobile refinements */
@media (max-width: 640px) {
  .storage-model-page {
    padding: 1rem;
    gap: 1rem;
  }

  .page-title {
    font-size: 1.15rem;
  }

  .station-select-group {
    width: 100%;
    flex-direction: column;
    align-items: stretch;
  }

  .station-select {
    width: 100%;
  }

  .card {
    padding: 1rem;
  }

  .input-row {
    grid-template-columns: 1fr;
    gap: 0.75rem;
  }

  .storage-bar-labels {
    flex-wrap: wrap;
    gap: 0.35rem;
  }

  .storage-percent-num {
    font-size: 1.5rem;
  }

  .metric-val {
    font-size: 1.05rem;
  }

  .formula-box code {
    white-space: normal;
    overflow-wrap: anywhere;
    font-size: 0.72rem;
  }
}

@media (max-width: 400px) {
  .metrics-summary-grid {
    grid-template-columns: 1fr;
  }
}
</style>