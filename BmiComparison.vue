<template>
  <div class="home">
    <header class="welcome">
      <h1 v-text="pageTitle"></h1>
    </header>
 
    <form class="row" @submit.prevent="handleSubmit">
      <div v-for="input in bmiData.Inputs" :key="input.id">
        <component :is="input.ComponentName" :item="input" v-model="userInputs[input.key]" />
      </div>
 
      <component
        v-for="button in bmiData.Buttons"
        :is="button.ComponentName"
        :key="button.id"
        :item="button"
        :disabled="button.on?.action === 'compare' && !canCompare"  
        @click="ButtonIsClick(button)"
      />
    </form>
  </div>
</template>


<script>
import { BmiComparisonRecipe } from '@/components/recipes/rBmiComparison'
 
import TextInput from '@/components/common/TextInput.vue'
import Buttons from "@/components/common/AddButtons.vue"
 
export default {
  name: 'BmiComparison',
  components: { TextInput, Buttons },
  data() {
    return {
      bmiData: BmiComparisonRecipe,
      userInputs: {
        Name: '',
        Weight: '',
        Height: '',
      },
      computedPeople: [], 
      canCompare: false, 
      pageTitle: 'BMI Comparison',
    }
  },
    methods: {
    handleSubmit() {
      // const { Name, Weight, Height } = this.userInputs
      const weight = parseFloat(this.userInputs.Weight)
      const heightCm = parseFloat(this.userInputs.Height)

      if (!this.userInputs.Name || isNaN(weight) || isNaN(heightCm) || heightCm <= 0) {
        console.log('⚠️ Please enter valid Name, Weight, and Height.')
        return
      }

      // Compute BMI
      const heightM = heightCm / 100
      const bmi = weight / (heightM * heightM)
      const roundedBmi = bmi.toFixed(2)

      // Determine BMI status
      let status = ''
      if (bmi < 18.5) status = 'Underweight'
      else if (bmi < 25) status = 'Normal weight'
      else if (bmi < 30) status = 'Overweight'
      else status = 'Obese'

      // Determine person number (starts from 1)
      const personNumber = this.computedPeople.length + 1

      // Log to console
      console.log(
        `Person ${personNumber}\n` +
        `Name: ${this.userInputs.Name}\n` +
        `Weight: ${this.userInputs.Weight} kg\n` +
        `Height: ${this.userInputs.Height} cm\n` +
        `BMI: ${roundedBmi}\n` +
        `Status: ${status}`
      )
  
      // Save to computed list
      this.computedPeople.push({
        Name: this.userInputs.Name,
        Weight: this.userInputs.Weight,
        Height: this.userInputs.Height,
        BMI: roundedBmi,
        Status: status
      })

      // Enable compare button only if 2+ people exist
      this.canCompare = this.computedPeople.length >= 2

      // Clear inputs for next person
      this.userInputs = { Name: '', Weight: '', Height: '' }
    },

    compareLatest() {
      if (this.computedPeople.length < 2) {
        console.log('⚠️ Not enough people to compare. Add at least two.')
        return
      }

      // Get the two most recent people
      const personA = this.computedPeople[this.computedPeople.length - 2]
      const personB = this.computedPeople[this.computedPeople.length - 1]

      console.log('📊 Comparison:')
      console.log(`${personA.Name} (BMI: ${personA.BMI}, ${personA.Status}) vs ${personB.Name} (BMI: ${personB.BMI}, ${personB.Status})`)

      if (personA.BMI > personB.BMI) {
        console.log(`${personA.Name} has a higher BMI.`)
      } else if (personA.BMI < personB.BMI) {
        console.log(`${personB.Name} has a higher BMI.`)
      } else {
        console.log(`Both have the same BMI.`)
      }
    },

    ButtonIsClick(button) {
      if (button.on?.action === 'compute') {
        this.handleSubmit()
      } else if (button.on?.action === 'compare') {
        this.compareLatest()
      }
    },
  },
}
</script>