<script setup lang="ts">
// const {
//   ratio_max = 32
// } = defineProps<{
//   ratio_max?: number
// }>()

const image_width = ref<number>(1)
const image_height = ref<number>(1)
const ratio_max = ref<number>(32)

const alert_message = ref<string>("")


class Ratio {
  constructor(
    public x: number,
    public y: number
  ) { }

  readonly error = ref<number>(0);
  readonly color = ref<string | undefined>(undefined);

  toString() {
    return `${this.x}:${this.y}`
  }
}

interface AccuracyRank {
  i: number;
  x: number;
  y: number;
  error: number;
}

// Create a sorted list of the error per each aspect-ratio
const createAccuracyRanking = (max_ratio = 32, ratio_input: number) => {

  const ranked_list: AccuracyRank[] = []
  let i = 0
  for (let iy = 1; iy <= max_ratio; iy++) {
    for (let ix = 1; ix <= max_ratio; ix++) {
      ranked_list.push({
        i: i++,
        x: ix,
        y: iy,
        error: Math.abs(ratio_input - (ix / iy))
      })
    }
  }

  ranked_list.sort((a, b) => { return a.error - b.error }) // Sort list based on error value: low to high
  // console.log(ranked_list) // Debug, very useful though, so leave this here for the forseeable future
  return ranked_list;
}

// Render the top "ratio_count" ratios on the RatioGrid DOM element
const visualizeAccuracyRanking = (ratios: Ratio[], ranked_list: AccuracyRank[], ratio_count = 16, filter_repetition = true) => {

  for (const ratio of ratios) {
    ratio.error.value = 0
    ratio.color.value = undefined
  }

  for (let i = 0; i < ratio_count; i++) {
    const ranking = ranked_list[i]!;
    const last_ranking = ranked_list[i - 1];


    // Filter out potential repeating occurances of aspect ratios, eg: 4:3 -> 8:6 -> 12:9
    // Usually, the user will be looking for the lowest-numbered aspect ratio you can get, so this is the default.
    // TODO: Filter out potential edgecases, such as 18:9 being more commonly desired than 2:1
    if (filter_repetition && i >= 1) {
      if (ranking.error === last_ranking?.error) {
        continue
      }
    }
    const ratio = ratios[ranking.i];

    if (!ratio) {
      throw new Error("when visualizing the accuracy, didn't find a ratio value")
    }

    ratio.error.value = ranking.error
    ratio.color.value = `rgb(${((i / ratio_count)) * 255}, ${(1 - (i / ratio_count)) * 255}, 0)`;

    // 1-(i/ratio_count) 1 -> 0
  }
}



const updateRatioView = (ratios: Ratio[], width: number, height: number) => {


  const input_ratio = width / height
  const best_ratios = createAccuracyRanking(32, input_ratio)
  // Visual Output
  visualizeAccuracyRanking(ratios, best_ratios, 3)

  const best_ratio = best_ratios[0]

  if (!best_ratio) {
    throw new Error("possibly_best_ratio is undefined")
  }

  // Text output
  let output = [];
  if (best_ratio.error === 0) {
    output.push(`Got an exact match for ${best_ratio.x}:${best_ratio.y}`)
  } else {
    output.push(`Got a ${((1 - best_ratio.error) * 100)}% match for ${best_ratio.x}:${best_ratio.y}`)

    // Check if an exact resolution can be suggested at the closest aspect ratio.
    // If so, add it to output.

    const x_in = width

    const y_in = height

    const corrected_x = (y_in / best_ratio.y) * best_ratio.x
    const corrected_y = (x_in / best_ratio.x) * best_ratio.y
    if (corrected_x % 1 === 0) { output.push(`An exact match at this resolution would be <i>${corrected_x}</i> x ${y_in}`) }
    if (corrected_y % 1 === 0) { output.push(`An exact match at this resolution would be ${x_in} x <i>${corrected_y}</i>`) }
  }

  alert_message.value = output.join('<br>')
}



let ratios = computed<Ratio[]>(() => {
  const ratios = []
  for (let y = 1; y <= ratio_max.value; y++) {
    for (let x = 1; x <= ratio_max.value; x++) {
      ratios.push(new Ratio(x, y))
    }
  }

  return ratios
})

watch([ratios, image_width, image_height], ([ratios, image_width, image_height]) => {
  updateRatioView(ratios, image_width, image_height)
})
</script>

<template>

  <input type="number" min="1" placeholder="Image Width (X)" v-model="image_width">
  <input type="number" min="1" placeholder="Image Height (Y)" v-model="image_height">
  <input type="number" min="1" placeholder="Ratio max" v-model="ratio_max">

  <p id="alert" v-html="alert_message"></p>

  <div id="ratio-atlas">
    <div class="ratio" v-for="ratio in ratios" :style="{ background: ratio.color.value }">
      <!-- <span :style="`font-size: ${4 / ratio.toString().length}em`">{{ ratio }}</span> -->
      <!-- <span :style="{fontSize: `${4 / ratio.toString().length}em`}">{{ ratio }}</span> -->
      <span>{{ ratio }}</span>
    </div>
  </div>

</template>

<style>
#ratio-atlas {
  display: inline-grid;
  grid-template-columns: repeat(v-bind(ratio_max), auto);
  border: solid gray 1px;
  padding: 2px;
  border-radius: 4px;
}

.ratio {
  width: 32px;
  height: 32px;
  font-size: 12px;
  font-family: 'Iosevka', monospace;
  font-weight: bold;
  background: #00F2;
  margin: 1px;
  padding: 0;
  text-align: center;
  overflow: hidden;
  border-radius: 2px;

  display: inline-flex;
  justify-content: center;
  align-items: center;
}

.ratio span {
  transform: rotate(-45deg);
}
</style>