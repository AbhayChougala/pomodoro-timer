
========================================
 Pomodoro Timer Web App
========================================

Project Overview:
This is a web-based Pomodoro Timer designed to improve focus and productivity
using timed work sessions. The app allows users to customize the timer duration,
track progress visually using a circular progress ring, and receive alerts
when the session ends.

Features:
- Customizable timer duration (1 to 120 minutes)
- Preset options: 15, 25, and 45 minutes
- Start, Pause, and Reset controls
- Circular progress ring surrounding the timer display
- Dark mode (dark blue theme) and light mode (light blue theme)
- Sound alert when the timer reaches zero
- Safe timing logic to prevent multiple setInterval bugs

Technologies Used:
- HTML5
- CSS3
- Vanilla JavaScript
- setInterval for countdown logic
- SVG for circular progress visualization

Project Structure:
- Single file implementation
  pomodoro-timer/
  └── index.html

How to Run:
1. Open index.html in any modern web browser.
2. Set the desired duration.
3. Click Start to begin the timer.

Usage Notes:
- Duration can only be changed when the timer is stopped.
- Pause temporarily halts the countdown.
- Reset stops the timer and restores the selected duration.
- Theme toggle switches between dark and light blue modes.

Learning Outcomes:
- Understanding JavaScript timing functions
- Preventing multiple interval execution
- UI state management
- Using SVG with CSS and JavaScript
- Implementing theme-based UI design

Future Enhancements:
- Pomodoro break cycles (work + break)
- Session history tracking
- Keyboard shortcuts
- Mobile-friendly enhancements

Author:
Developed as part of a web development lab project
to practice JavaScript timers and UI behavior.
