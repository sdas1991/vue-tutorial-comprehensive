<template>
  <div>
    <header class="header">
      <h1>🎓 Vue.js Mastery Course</h1>
      <p>From Beginner to Advanced - Interactive & Hands-On</p>
    </header>

    <div class="progress-tracker">
      <h3 style="color: #667eea;">📍 Current Progress</h3>
      <p style="margin: 10px 0; color: #666;">Lesson 1: What is Vue and Why Use It?</p>
      <div class="progress-bar">
        <div class="progress-fill" style="width: 5%"></div>
      </div>
    </div>

    <div class="lesson-container">
      <h2 class="lesson-title">
        📘 Lesson 1: What is Vue and Why Use It?
      </h2>
      <p class="lesson-subtitle">
        See reactivity in action! Both examples below do the same thing, just with different syntax.
      </p>

      <div class="split-view">
        <Lesson1CompositionAPI />
        <Lesson1OptionsAPI />
      </div>

      <div class="explanation" style="margin-top: 30px;">
        <h4>🤔 Which API Should You Use?</h4>
        <p><strong>Composition API</strong> (Modern, Recommended):</p>
        <ul style="margin-left: 20px; margin-top: 8px;">
          <li>✅ Better TypeScript support</li>
          <li>✅ More flexible and reusable</li>
          <li>✅ Easier to organize complex logic</li>
          <li>✅ Industry standard for new projects</li>
        </ul>
        <br>
        <p><strong>Options API</strong> (Classic, Still Valid):</p>
        <ul style="margin-left: 20px; margin-top: 8px;">
          <li>✅ Easier for absolute beginners</li>
          <li>✅ More structured and organized</li>
          <li>✅ Used in many existing projects</li>
        </ul>
        <br>
        <p style="background: #fffbeb; padding: 10px; border-left: 4px solid #f59e0b; margin-top: 10px;">
          <strong>💡 My Recommendation:</strong> Learn both! We'll focus on Composition API but show Options API equivalents. This makes you versatile and hireable.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import Lesson1CompositionAPI from './components/Lesson1CompositionAPI.vue'
import Lesson1OptionsAPI from './components/Lesson1OptionsAPI.vue'
</script>

<style scoped>
ul {
  color: #2d3748;
  line-height: 1.8;
}
</style>
