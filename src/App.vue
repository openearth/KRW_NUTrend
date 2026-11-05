<template>
  <app-shell header-title="KRW-NUTrend" @reset-bounds="onResetBounds">
    <template slot="header-left">
      <v-btn icon @click="onStartTour">
        <v-icon>mdi-flag-outline</v-icon>
      </v-btn>
    </template>
    <template slot="header-right">
      <v-menu offset-y>
        <template #activator="{ on, attrs }">
          <v-btn
            text
            v-bind="attrs"
            v-on="on"
          >
            Meer informatie
          </v-btn>
        </template>
        <v-list>
          <v-list-item
            v-for="(report, index) in reports"
            :key="index"
            :href="report.url"
            target="_blank"
          >
            <v-list-item-title>{{ report.title }}</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>
     
      <v-btn href="mailto:krw-nutrend@deltares.nl" text>
        Contact
      </v-btn>
    </template>

    <legal-dialog
      title="KRW-NUTrend"
      button-text="Accepteren"
      :body="legalText"
      :checkboxes="checkboxes"
      storage="local"
    />
    <tour-manager ref="tourManager" />
    <v-fade-transition mode="out-in">
      <map-title v-if="activeMap" :title="activeMap.title " />
    </v-fade-transition>
    <v-fade-transition mode="out-in">
      <map-legend
        v-if="showLegend"
        :items="legend"
        :title="legendTitle"
      />
    </v-fade-transition>
    <div
      slot="map"
      class="map-tour-wrapper"
    >
      <div
        class="tour-step-map-anchor"
        data-v-step="kaart"
      />
      <mapbox-map :access-token="accessToken">
        <base-layer
          v-if="availableBaseMap"
          :options="availableBaseMap"
          @base-layer-is-loaded="onBaseLayerIsLoaded"
        />
      
        <div v-if="baseLayerIsAvailable && activeMapLayer" :key="activeMapLayer.id">
          <map-layer
            :options="activeMapLayer"
          />
          <map-controls v-if="activeMapLayer" :layer="activeMapLayer" />
        </div>
        <div v-if="activeDiffMapLayers.length">
          <map-layer
            v-for="layer in activeDiffMapLayers"
            :key="layer.id" 
            :options="layer"
          /> 
        </div>
        <v-mapbox-scale-control :options="scaleBarOptions" />
      
        <div v-if="activeDiffMapLayers.length">
          <map-controls
            v-for="layer in activeDiffMapLayers"
            :key="layer.id" 
            :layer="layer"
          /> 
        </div>
        <map-controls-zoom
          v-if="zoomBounds.length"
          :bounds="zoomBounds"
        />
      </mapbox-map>
    </div>
  </app-shell>
</template>


<script>
  import { mapActions, mapGetters, mapState } from 'vuex'

  import legalMarkdown from '~/content/legal.md'
  

  import { MapboxMap } from '@deltares/vue-components'

  import AppShell from '~/components/AppShell/AppShell'
  import LegalDialog from '~/components/LegalDialog/LegalDialog'
  import MapControls from '~/components/MapControls/MapControls'
  import MapLegend from '~/components/MapLegend/MapLegend'
  import MapTitle from '~/components/MapTitle/MapTitle'
  import BaseLayer from '~/components/MapBoxLayer/BaseLayer'
  import MapLayer from '~/components/MapBoxLayer/MapLayer'
  import MapControlsZoom from '~/components/MapControls/MapControlsZoom'
  import TourManager from '~/components/TourManager/TourManager'
  import reports from '~/config/reports.json'

  export default {
    components: {
      AppShell,
      MapboxMap,
      LegalDialog,
      MapControls,
      MapLegend,
      MapTitle,
      BaseLayer,
      MapControlsZoom,
      MapLayer,
      TourManager,
    },
    data: () => ({
      accessToken: process.env.VUE_APP_MAPBOX_TOKEN,
      legalText: '',
      checkboxes: [
        'Functionele en analytische cookies accepteren',
        'Alleen functionele cookies',
      ],
      layers: [],
      scaleBarOptions: {
        maxWidth: 80,
        unit: 'metric',
      },
      mapLayer: null,
      baseLayerIsAvailable: false,
      zoomBounds: [],
      reports: reports,
      diffLayers: [],
      hardReload: false,
    }),
    computed: {
      ...mapState('layers', [ 'activeMap', 'legend', 'timeOption', 'clickedPointBbox', 'activeMapLocation' ]),
      ...mapState('charts', [ 'data' ]),
      ...mapState('filters', [ 'selectedTimestamp', 'selectedType' ]),
      ...mapGetters('layers', [ 'activeMapLayer', 'activeDiffMapLayers', 'availableBaseMap', 'layerBbox', 'legendTitle' ]),
      showLegend() {
        return this.legend.length
      },
    },
    watch: { 
      clickedPointBbox() {
        if (this.clickedPointBbox.length) {
          this.zoomBounds = this.clickedPointBbox
        }
      },
      layerBbox() { 
        // Only auto-zoom to layer extent if no point is currently clicked
        if (!this.clickedPointBbox || this.clickedPointBbox.length === 0) {
          this.zoomBounds = this.layerBbox
        }
      },
      activeDiffMapLayers() {
        if (this.activeDiffMapLayers.length === 3) {
          this.diffLayers = this.activeDiffMapLayers
          this.hardReload = true
        }else{
          this.diffLayers = []
          this.hardReload = false
        }
      },
      activeMapLocation() {
        //this.resetChartsData()
        if (this.selectedType === 'concentration' && this.activeMapLocation) {
          this.getChartsData()
        } 
        if (this.selectedType === 'trends' && this.activeMapLocation) {
          this.createImageUrl()
        } 
      },
    },
    created() {
      this.legalText = legalMarkdown
      this.getLocations()
    },
    methods: {
      ...mapActions('locations', [ 'getLocations' ]),
      ...mapActions('charts', [
        'getChartsData', 'resetChartsData','createImageUrl',
      ]),
      onBaseLayerIsLoaded(){
        this.baseLayerIsAvailable = true
      },
      onResetBounds(event) {
        this.zoomBounds = event
      },
      onStartTour() {
        this.$refs.tourManager.startTour()
      },
    },
  }
</script>

<style lang="scss">
  .map-tour-wrapper {
    position: relative;
    width: 100%;
    height: 100%;
  }

  .tour-step-map-anchor {
    position: absolute;
    z-index: 1;
    top: 50%;
    left: 50%;
    width: 1px;
    height: 1px;
    pointer-events: none;
  }
</style>
