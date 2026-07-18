
<script setup>
  onMounted(()=> { 
     
    // Generate the HTML grid to show all aspect ratios
    // returns an element to be appended to the DOM
    const genRatioGrid = (max_ratio) => {

      const rg_root_element = document.createElement('div');
      rg_root_element.classList = ('ratio-grid');
      rg_root_element.style.display = "inline-grid";
      rg_root_element.style.gridTemplateColumns = "auto ".repeat(max_ratio);

      for(let y = 1; y<=max_ratio; y++) {
        for(let x = 1; x<=max_ratio; x++) {
          const rg_cel_element = document.createElement('td');
            const rg_ratio_element = document.createElement('div');
            rg_ratio_element.classList.add('ratio');
              const rg_label_element = document.createElement('span');
              rg_label_element.innerText = `${x}:${y}`;
              rg_ratio_element.appendChild(rg_label_element)
            rg_root_element.appendChild(rg_ratio_element)
        }
      }
      return rg_root_element;
    }

    // Create a sorted list of the error per each aspect-ratio
    const createAccuracyRanking = (max_ratio = 32, ratio_input) => {

      const ranked_list = []
      let i = 0
      for(let iy = 1; iy<=max_ratio; iy++) {
        for(let ix = 1; ix<=max_ratio; ix++) {
          ranked_list.push({
            i: i++,
            x: ix,
            y: iy,
            error: Math.abs(ratio_input - ( ix / iy ))
          })
        }
      }

      ranked_list.sort((a, b) => { return a.error - b.error }) // Sort list based on error value: low to high
      // console.log(ranked_list) // Debug, very useful though, so leave this here for the forseeable future
      return ranked_list;
    }

    const COMMON_RATIOS = [
      { value:     4/3,    name: "4:3 - Standard \"Fullscreen\" format"},
      { value:    16/9,    name: "16:9 - Standard \"Widescreen\" format"},
      { value:    21/9,    name: "21:9 - Commonly advertised \"Ultrawide\" aspect ratio for Computer monitors"},
      { value:    32/9,    name: "32:9 - Commonly advertised \"Super\"-\"Ultrawide\" aspect ratio for Computer monitors"},
      { value:    48/9,    name: "Triple 16:9 monitor setup, sometimes branded as \"AMD Eyefinity\" or \"Nvidia Surround\""},
      { value:  2.39/1,    name: "2.39 - \"Cinescope\" aspect ratio, common in film"},
      { value:  2.35/1,    name: "2.35 - \"Scope\" format, often misstakenly confused for 2.39 Cinescope"},
      { value: 1.375/1,    name: "1.375 - Academy Ratio"},
      { value:  3440/1440, name: "Common 1440p \"21:9\" Ultrawide (3440x1440)"},
      { value:  2560/1080, name: "Common 1080p \"21:9\" Ultrawide (2560x1080)"},
    ]

    const rankRatioList = (ratio_list, input_ratio) => {

      ratio_list.forEach(ratio => {
        ratio.error = Math.abs(input_ratio - ratio.value)
      });
      ratio_list.sort((a, b) => { return a.error - b.error }) // Sort list based on error value: low to high
      return ratio_list;
    }

    // Render the top "ratio_count" ratios on the RatioGrid DOM element
    const visualizeAccuracyRanking = (ranked_list, grid_element, ratio_count = 16, filter_repetition = true) => {

      grid_element.querySelectorAll('.ratio').forEach((ratio_element) => {ratio_element.style.background = 'white'})

      for(let i = 0; i<ratio_count; i++) {
        // Filter out potential repeating occurances of aspect ratios, eg: 4:3 -> 8:6 -> 12:9
        // Usually, the user will be looking for the lowest-numbered aspect ratio you can get, so this is the default.
        // TODO: Filter out potential edgecases, such as 18:9 being more commonly desired than 2:1
        if(filter_repetition && i>=1) {
          if (ranked_list[i].error == ranked_list[i-1].error) {
            continue
          }
        }
        const ratio_element = grid_element.querySelectorAll('.ratio')[ranked_list[i].i];
        ratio_element.style.background = `rgb(${((i/ratio_count))*255}, ${(1-(i/ratio_count))*255}, 0)`;
        // 1-(i/ratio_count) 1 -> 0
      }
    }

    const ratio_grid = genRatioGrid(32);
    document.body.appendChild(ratio_grid)

    const computeInputRatio = () => {
      // Parse input and calculate decimal aspect-ratio
      const x_in = parseInt(document.querySelector("#src-x").value)
      const y_in = parseInt(document.querySelector("#src-y").value)
      const ratio = x_in / y_in
      if (ratio === NaN ) { return }
      return ratio
    }

    const updateRatioView = () => {
      const input_ratio = computeInputRatio()
      const best_ratios = createAccuracyRanking(32, input_ratio)
      const common_ratio_ratings = rankRatioList(COMMON_RATIOS, input_ratio)
      // Visual Output
      visualizeAccuracyRanking(best_ratios, ratio_grid, 3)

      // Text output
      let output = [];
      if (best_ratios[0].error == 0) {
        output.push(`Got an exact match for ${best_ratios[0].x}:${best_ratios[0].y}`)
      } else {
        output.push(`Got a ${((1-best_ratios[0].error)*100)}% match for ${best_ratios[0].x}:${best_ratios[0].y}`)

        // Check if an exact resolution can be suggested at the closest aspect ratio.
        // If so, add it to output.
        const x_in = parseInt(document.querySelector("#src-x").value)
        const y_in = parseInt(document.querySelector("#src-y").value)
        const corrected_x = parseFloat( ( y_in / best_ratios[0].y ) * best_ratios[0].x )
        const corrected_y = parseFloat( ( x_in / best_ratios[0].x ) * best_ratios[0].y )
        if (corrected_x % 1 == 0) { output.push(`An exact match at this resolution would be <i>${corrected_x}</i> x ${y_in}`) }
        if (corrected_y % 1 == 0) { output.push(`An exact match at this resolution would be ${x_in} x <i>${corrected_y}</i>`) }
      }
      document.querySelector("#alert").innerHTML = output.join('<br>')
    }

    document.querySelector("#finger").addEventListener('click', updateRatioView )
    document.querySelector("#src-x").addEventListener('change', updateRatioView )
    document.querySelector("#src-y").addEventListener('change', updateRatioView )


  })

</script>

<template>
  <input type="number" min="1" id="src-x" placeholder="Image Width (X)">
  <input type="number" min="1" id="src-y" placeholder="Image Height (Y)">
  <button id="finger">Calc!</button>
  <p id="alert"></p>
</template>

<style>

.ratio-grid {
  border: solid gray 1px;
  padding: 2px;
  border-radius: 4px;
}

.ratio {
  width: 32px;
  height: 32px;
  font-size: 12px;
  font-family: 'Courier New', Courier, monospace;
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