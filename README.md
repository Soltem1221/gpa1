# BDU GPA Calculator

A professional GPA calculator built with React for Bahir Dar University students. Calculate your GPA based on BDU's grading system with an intuitive, modern interface.

## Features

- ✅ BDU-compliant grading scale (A+ to F)
- ✅ Real-time GPA calculation
- ✅ Credit hours tracking
- ✅ Quality points calculation
- ✅ Performance status indicators
- ✅ Responsive design for mobile and desktop
- ✅ Form validation
- ✅ Clean, professional UI

## Grading Scale

| Grade | Grade Points |
|-------|-------------|
| A+, A | 4.0 |
| A-    | 3.7 |
| B+    | 3.3 |
| B     | 3.0 |
| B-    | 2.7 |
| C+    | 2.3 |
| C     | 2.0 |
| C-    | 1.7 |
| D+    | 1.3 |
| D     | 1.0 |
| F     | 0.0 |

## Installation

1. Install dependencies:
```bash
npm install
```

2. Run development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Usage

1. Enter your course name
2. Select credit hours (1-6)
3. Choose your grade from the dropdown
4. Click "Add Course"
5. View your calculated GPA and academic status

## Project Structure

```
src/
├── components/
│   ├── CourseForm.jsx      # Form for adding courses
│   ├── CourseList.jsx      # List of all courses
│   ├── CourseRow.jsx       # Individual course row
│   └── GpaSummary.jsx      # GPA display and statistics
├── styles/
│   ├── global.css          # Global styles
│   └── gpa.css             # Component-specific styles
├── App.jsx                 # Main application component
└── main.jsx                # Application entry point
```

## React Concepts Demonstrated

- Controlled form inputs
- State management with useState
- Component composition
- Props and callbacks
- Conditional rendering
- Array mapping and filtering
- Form validation
- Event handling

## Technologies Used

- React 18
- Vite
- CSS3 with modern features
- ES6+ JavaScript

## Academic Status Levels

- **Excellent**: GPA ≥ 3.5
- **Very Good**: GPA ≥ 3.0
- **Good**: GPA ≥ 2.5
- **Satisfactory**: GPA ≥ 2.0
- **Needs Improvement**: GPA < 2.0

## License

MIT License - Free to use for educational purposes

---

Built with ❤️ for Bahir Dar University students
