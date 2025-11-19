<template>
  <div class="demo-box">
    <span class="api-label options">Options API</span>

    <div class="explanation">
      <h4>🎯 How it works:</h4>
      <p>We organize our component into sections: <code class="code-highlight">data()</code> for state, <code class="code-highlight">methods</code> for functions. Vue merges everything together.</p>
    </div>

    <div class="counter-display">{{ count }}</div>

    <div class="button-group">
      <button @click="increment">➕ Increment</button>
      <button @click="decrement">➖ Decrement</button>
      <button @click="reset">🔄 Reset</button>
    </div>

    <div class="explanation" style="margin-top: 20px;">
      <h4>✨ What's happening?</h4>
      <p>When you click a button:</p>
      <ol style="margin-left: 20px; margin-top: 10px;">
        <li>The method runs and updates <code class="code-highlight">this.count</code></li>
        <li>Vue detects the change (reactivity!)</li>
        <li>Vue automatically updates the display</li>
        <li>Same result, different syntax!</li>
      </ol>
    </div>
  </div>
</template>

<script>
export default {
  // data() returns an object with reactive properties
  data() {
    return {
      count: 0  // No .value needed here - just plain JavaScript
    }
  },

  // methods contains all our functions
  methods: {
    increment() {
      this.count++  // Access data using 'this'
    },

    decrement() {
      this.count--
    },

    reset() {
      this.count = 0
    }
  }

  // 🔥 Key Point: Vue automatically makes data and methods available
  // You access them with 'this' in methods, and directly in template
}
</script>

<style scoped>
ol {
  color: #2d3748;
}

code {
  background: #2d3748;
  color: #68d391;
  padding: 2px 6px;
  border-radius: 4px;
  font-family: 'Courier New', monospace;
  font-size: 13px;
}
</style>
