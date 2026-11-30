# Task 1: Website Plan

## Chosen Organisation
Haramaya Tech & Coding Hub (an educational and software training initiative for students and beginners).

## Target Visitors
- University and high school students learning foundational web development and programming.
- Mentors, instructors, and community members looking for workshops and study schedules.
- Prospective learners interested in joining structured cohort sessions.

## Page Plan
1. `index.html` (Home): Introduction to the organisation, overview of learning tracks, featured highlights, and primary navigation to all four pages.
2. `about.html` (About): Mission, core values, learning approach, and how visitors can reach the team.
3. `schedule.html` (Schedule): Upcoming sessions, weekly study/workshop timetable, and session details presented in a structured semantic format.
4. `register.html` (Register): Accessible registration form allowing prospective participants to sign up for sessions and select their learning track.

## Documentation Questions

### 1. What is the difference between a tag, an element and an attribute?
A tag is the markup syntax enclosed in angle brackets (such as `<p>` or `</p>`) that marks the start or end of HTML content. An element is the complete structure formed by an opening tag, its inner content (if any), and its closing tag. An attribute is extra configuration placed inside an opening tag as a name-value pair (such as `lang="en"` or `href="about.html"`) that provides additional information or behavior.

### 2. Which void elements did you use, and why do they have no closing tag?
In `index.html`, I used `<meta>` void elements (`<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">`). Void elements have no closing tag because they cannot hold child nodes or text content inside them; all of their information is passed through attributes.

### 3. What does rel="noopener" protect against?
Using `rel="noopener"` on external links opened in a new tab (`target="_blank"`) prevents the newly opened page from accessing `window.opener` and redirecting or manipulating the original tab (a security issue known as reverse tabnabbing), while also keeping browsing contexts separated for performance and isolation.

### 4. What can differ between the HTML you wrote and what the Elements panel shows?
The browser parses HTML and builds the live DOM tree in the Elements panel, which can auto-close unclosed tags, normalize whitespace or entity formatting, insert implied structural nodes during parsing, or reflect changes made dynamically by scripts or browser extensions.
