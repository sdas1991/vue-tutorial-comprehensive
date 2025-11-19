# 🎓 Vue.js Mastery Course - From Beginner to Advanced

Welcome to your comprehensive, hands-on Vue.js learning journey! This course uses Docker to provide a consistent development environment.

## 🚀 Quick Start

### Prerequisites
- Docker installed ([Get Docker](https://docs.docker.com/get-docker/))
- Docker Compose installed (usually comes with Docker Desktop)

### Getting Started

1. **Start the development server:**
   ```bash
   docker-compose up --build
   ```

2. **Open your browser:**
   ```
   http://localhost:5173
   ```

3. **Start learning!** The app will hot-reload as you make changes.

### Useful Docker Commands

```bash
# Start containers
docker-compose up

# Start containers in background
docker-compose up -d

# Stop containers
docker-compose down

# View logs
docker-compose logs -f

# Rebuild containers (after dependency changes)
docker-compose up --build

# Execute commands inside container
docker-compose exec vue-app npm install <package-name>

# Open shell in container
docker-compose exec vue-app sh
```

## 📚 Course Structure

### Lesson 1: What is Vue and Why Use It? ✅ (Current)
**Goals:**
- Understand what Vue.js is
- See reactivity in action
- Compare Composition API vs Options API
- Set up your development environment

**Exercise:** ✍️ See below

**Quiz:** 📝 See below

---

## ✍️ Lesson 1 Exercise

### Task: Create Your First Reactive Component

Create a new component called `GreetingCard.vue` that:

1. Has a reactive `name` variable (default: "Student")
2. Has a reactive `greeting` variable (default: "Hello")
3. Displays: "Hello, Student!" (using the variables)
4. Has a button that changes the greeting to "Welcome"
5. Has a button that changes the name to your actual name

**Where to create it:**
```
src/components/exercise/GreetingCard.vue
```

**Hint:**
- Use `ref()` for Composition API
- Use `data()` for Options API
- Pick ONE approach to start with
- Use template interpolation: `{{ variableName }}`

**Bonus Challenge:**
Create both versions (Composition API AND Options API) and compare them!

---

## 📝 Lesson 1 Quiz

Test your understanding! Answer these questions:

### Question 1: What is Reactivity?
**A)** Making components responsive to screen size
**B)** Automatically updating the UI when data changes
**C)** Making buttons clickable
**D)** Writing reactive CSS

<details>
<summary>Click for answer</summary>
<strong>Answer: B</strong> - Reactivity means the UI automatically updates when the underlying data changes. Vue tracks dependencies and re-renders only what's necessary.
</details>

### Question 2: In Composition API, how do you access the value of a ref?
**A)** `count`
**B)** `count.value`
**C)** `this.count`
**D)** `count()`

<details>
<summary>Click for answer</summary>
<strong>Answer: B</strong> - In JavaScript, you access ref values using `.value`. In the template, Vue unwraps it automatically so you can just use `{{ count }}`.
</details>

### Question 3: What does `<script setup>` do?
**A)** It makes the component load faster
**B)** It's required for all Vue components
**C)** It automatically exposes variables/functions to the template
**D)** It adds TypeScript support

<details>
<summary>Click for answer</summary>
<strong>Answer: C</strong> - `<script setup>` is syntactic sugar that automatically exposes all top-level bindings to the template. No need to return them!
</details>

---

## 🗂 Micro-Project: Personal Counter

Create a personalized counter with these features:

**File:** `src/components/projects/PersonalCounter.vue`

**Requirements:**
1. Counter starts at 0
2. Three buttons: Increment, Decrement, Reset
3. Display the count in a large, styled format
4. Add a "Double" button that multiplies the count by 2
5. Add a "Custom" button that adds a custom amount (hard-coded to 10)
6. Show a message when count is:
   - Negative: "Going backwards!"
   - Zero: "Back to zero"
   - Positive: "Moving forward!"

**Bonus:**
- Style it beautifully with your own CSS
- Add hover effects to buttons
- Use emojis to make it fun

---

## 🎯 Learning Path Preview

### Project 1: 📝 Todo App (Lessons 2-5)
- Components
- Props & Emits
- Lists & Conditional Rendering
- Two-way binding

### Project 2: 🌤 Weather Dashboard (Lessons 6-10)
- API Calls
- Composables
- Loading states
- Error handling

### Project 3: 🛒 E-Commerce App (Lessons 11-15)
- Vue Router
- Pinia State Management
- Forms & Validation
- Advanced patterns

### Project 4: 📡 Real-Time Chat (Lessons 16-18)
- WebSockets
- Complex state
- Animations

### Project 5: 🗂 Admin Dashboard (Lessons 19-22)
- Authentication
- Charts & Data Viz
- Performance optimization
- Best practices

---

## 📁 Project Structure

```
vue-tutorial-comprehensive/
├── docker-compose.yml          # Docker configuration
├── Dockerfile                  # Container setup
├── package.json                # Dependencies
├── vite.config.js              # Vite configuration
├── index.html                  # Entry HTML
└── src/
    ├── main.js                 # App entry point
    ├── App.vue                 # Root component
    ├── assets/
    │   └── styles.css          # Global styles
    └── components/
        ├── Lesson1CompositionAPI.vue
        ├── Lesson1OptionsAPI.vue
        ├── exercise/           # Your exercises here
        └── projects/           # Your projects here
```

---

## 🛠 Troubleshooting

### Port 5173 already in use
```bash
# Change port in docker-compose.yml:
ports:
  - "3000:5173"  # Use port 3000 instead
```

### Changes not reflecting
```bash
# Rebuild containers
docker-compose down
docker-compose up --build
```

### Permission issues
```bash
# On Linux, you may need to change file ownership
sudo chown -R $USER:$USER .
```

---

## 🎓 How to Use This Course

1. **Read the lesson** in the browser (rendered components)
2. **Examine the code** in your editor
3. **Complete the exercise** in the designated folder
4. **Take the quiz** to test understanding
5. **Build the micro-project** to solidify knowledge
6. **Ask questions** - type them in a `QUESTIONS.md` file
7. **Move to next lesson** only when comfortable

---

## 📞 Need Help?

- Examine the example components in `src/components/`
- Check the Vue.js docs: https://vuejs.org
- Review the code comments - they explain everything!

---

## ✅ Lesson 1 Completion Checklist

- [ ] Docker containers running successfully
- [ ] Viewed the app at http://localhost:5173
- [ ] Clicked buttons and saw reactive updates
- [ ] Understood the difference between Composition API and Options API
- [ ] Completed the exercise (GreetingCard.vue)
- [ ] Passed the quiz (3/3 correct)
- [ ] Built the micro-project (PersonalCounter.vue)

**When you've completed all items, you're ready for Lesson 2!**

---

Made with ❤️ for aspiring Vue developers
