<template>
  <div v-if="showBestTimes && numResponses > 1" class="tw-mt-1 tw-mb-4 tw-pl-1 tw-pr-2">
    <div class="tw-mb-1 tw-text-xs tw-text-dark-gray">
      Show {{ daysOnly ? "days" : "times" }} with at least
      <strong>{{ clampedMinOverlap }}</strong>
      overlapping responses
    </div>
    <v-slider
      :min="1"
      :max="maxOverlap"
      :step="step"
      :input-value="clampedMinOverlap"
      hide-details
      dense
      thumb-label
      @input="onInput"
      @change="onInput"
    />
  </div>
</template>

<script>
export default {
  name: "BestTimesMinOverlapSlider",
  props: {
    showBestTimes: { type: Boolean, required: true },
    numResponses: { type: Number, required: true },
    minOverlap: { type: Number, default: null },
    daysOnly: { type: Boolean, default: false },
  },
  computed: {
    maxOverlap() {
      return Math.max(1, this.numResponses)
    },
    clampedMinOverlap() {
      const fallback = this.maxOverlap
      const raw = this.minOverlap ?? fallback
      return Math.min(this.maxOverlap, Math.max(1, raw))
    },
    step() {
      const n = this.maxOverlap
      if (n <= 10) return 1
      if (n <= 30) return 2
      if (n <= 75) return 5
      return 10
    },
  },
  methods: {
    onInput(value) {
      const current = value ?? this.clampedMinOverlap
      if (current >= this.maxOverlap - this.step / 2) {
        this.$emit("update:minOverlap", this.maxOverlap)
        return
      }
      const rounded =
        Math.round(current / this.step) * this.step
      const clamped = Math.min(this.maxOverlap, Math.max(1, rounded))
      this.$emit("update:minOverlap", clamped)
    },
  },
}
</script>
