# Student Grade & Class Performance Dashboard

An interactive dashboard that helps a teacher see, at a glance, **which students need support**. It compares a class's grades in Romanian, Mathematics and Computer Science between last year and this year.

🌐 **Live demo:** https://emyemilia.github.io/student-grade-dashboard/

![Dashboard screenshot](screenshot.png)

> All data is **synthetic**. The 27 students are made up and contain no real student information.

## Features

- **Key figures** at the top: number of students shown, current average, change from last year, and how many students have a grade below 5
- **Bar chart** comparing each subject's average, last year vs. this year
- **Donut chart** of students by risk group:
  - **A**: at least one grade below 5
  - **B**: lowest grade between 5 and 6.99 (at risk)
  - **C**: all other students
- **Filters** by subject and by risk group, plus **search** by student name
- **Student table** sorted from the weakest grade, with arrows showing improvement or decline since last year
- **Responsive** layout for phones and tablets, with automatic **dark mode**

## Built with

- HTML, CSS and JavaScript, with no build step
- [Chart.js](https://www.chartjs.org/) for the charts

The interface is in Romanian, because it was designed for use in a Romanian school.

## Run it

Open `index.html` in any web browser. That's all you need.

## Author

**Andreea Costin**, Mathematics & Computer Science teacher
