<template>
  <v-tour
    name="globalTour"
    :steps="steps"
    :options="tour.options"
  />
</template>

<script>
  import tour from '~/config/tour.json'

  export default {
    name: 'TourManager',
    data() {
      return {
        steps: [],
        tour,
      }
    },
    methods: {
      startTour() {
        this.steps = tour.steps.filter((step) => {
          const isAvailable = !step.target || document.querySelector(step.target) !== null
          if (!isAvailable) {
            console.warn(`Tour step skipped, target not found: ${ step.target }`)
          }
          return isAvailable
        })

        if (this.steps.length === 0) {
          console.error('No steps defined for the tour.')
          return
        }

        // v-tour only receives the new steps prop on the next render
        this.$nextTick(() => {
          this.$tours.globalTour.start()
        })
      },
    },
  }
</script>
