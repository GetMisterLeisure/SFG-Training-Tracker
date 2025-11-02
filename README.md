# SFG Training Tracker

A web application for tracking your 18-month StrongFirst Kettlebell Instructor (SFG) certification training program. Built specifically for your training journey with integrated rest timers and detailed progression tracking.

## Features

- **Complete Training Program**: All three phases (Foundation, Strength & Skill Development, Certification Preparation) with detailed daily workouts from your personalized program
- **Integrated Rest Timers**: Each exercise with prescribed rest includes a built-in countdown timer with Start/Pause/Resume/Reset controls
- **Progress Tracking**: Mark workouts as completed with visual progress bars for each phase
- **Collapsible Progression Guides**: Detailed month-by-month progression instructions for each phase
- **Mobile Responsive**: Works seamlessly on desktop, tablet, and smartphone
- **Offline Storage**: Your progress is saved automatically in your browser
- **Program Information**: Complete details about certification requirements, equipment, schedule, and recommendations

## Quick Start

### Option 1: Use Locally (Immediate)

1. Download the `index.html` file
2. Double-click to open in your browser
3. Start tracking your workouts!

### Option 2: Deploy to GitHub Pages (Recommended for Multi-Device Access)

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Name it `sfg-training-tracker` (or any name you prefer)
   - Make it Public
   - Click "Create repository"

2. **Upload the file:**
   - Click "uploading an existing file"
   - Drag and drop the `index.html` file
   - Commit the file

3. **Enable GitHub Pages:**
   - Go to your repository Settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click Save
   - Your site will be live at: `https://yourusername.github.io/sfg-training-tracker`

4. **Access from any device:**
   - Visit the URL from your phone, tablet, or computer
   - Bookmark it for quick access
   - Your progress saves separately on each device

## How to Use

### Tracking Workouts

1. Click on any phase to expand it and see the collapsible progression guide
2. Click the progression guide header to view detailed month-by-month instructions
3. Each phase shows three workout days (Day 1, Day 2, Day 3)
4. Review the exercises and prescribed rest periods
5. Click "Mark Complete" after finishing a workout
6. Track your progress with the visual progress bars for each phase

### Using the Integrated Rest Timers

1. Each exercise with a prescribed rest period has a timer built into the exercise card
2. Click "Start" to begin the countdown for the prescribed rest time
3. Use "Pause" to pause the timer if needed
4. Use "Resume" to continue a paused timer
5. Use "Reset" to clear the timer and start fresh
6. Timer turns red when under 10 seconds remaining
7. Audio alert sounds when rest time is complete (if browser supports it)

### Navigation

- **Training Program**: View and track all workouts with integrated timers
- **Program Info**: Review certification requirements, equipment, schedule, and recommendations
- **Reset Progress**: Clear all tracked workouts (use with caution!)

## Training Program Overview

### Phase 1: Foundation Building (Months 1-6)
- Build technical proficiency and work capacity
- Progress from 16kg to 24kg work
- Establish consistent training rhythm with ring work
- Detailed progressions for Months 1-2, 3-4, and 5-6

### Phase 2: Strength & Skill Development (Months 7-12)
- Increase loads and develop heavy bell proficiency
- Build snatch capacity with ladders and volume work
- Introduce heavier pressing and pulling
- Detailed progressions for Months 7-9 and 10-12

### Phase 3: Certification Preparation (Months 13-18)
- Peak for certification testing with rotating protocols
- Practice snatch test regularly
- Simulate full certification weekend
- Taper appropriately before test
- Detailed progressions for Months 13-14, 15, 16, 17, and 18

## Certification Requirements

At 200 lbs bodyweight, you'll test with 24kg kettlebells:

- **Snatch Test**: 100 snatches in 5 minutes
- **Six Movement Screen**: Swing, Double Clean, Press, Double Front Squat, Snatch, Turkish Get-Up
- **Teaching Demonstration**: Ability to coach and correct technique

## Equipment Needed

- Two 16kg kettlebells
- Two 24kg kettlebells
- One 32kg kettlebell
- Adjustable gymnastic rings

## Technical Details

- Built with React 18
- Styled with Tailwind CSS
- Progress stored in browser localStorage
- No backend required
- Works offline after initial load
- Integrated rest timers with audio alerts

## Tips for Success

1. **Consistency**: Follow the 3x per week schedule with rest days between sessions
2. **Technique First**: Perfect form is more important than completing every rep
3. **Use the Timers**: The integrated rest timers help you stick to prescribed recovery periods
4. **Review Progressions**: Expand the progression guides to understand what changes each month
5. **Recovery**: Sleep 7-9 hours, do daily mobility work
6. **Grip Care**: File calluses, use chalk, consider gymnastics grips for high-volume days
7. **Community**: Consider working with an SFG coach, especially in the final 3-6 months
8. **Nutrition**: Maintain bodyweight, get adequate protein (0.8-1g per lb)

## Data Storage

This app saves your progress locally in your browser using localStorage:
- Progress is stored per device
- To backup progress, use the same device consistently
- Or deploy to GitHub Pages and access from multiple devices (progress saves per device)
- No data is sent to any server

## Browser Compatibility

Works best in modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This training tracker is based on the StrongFirst training methodology and is intended for personal use in preparing for SFG certification.

---

**Good luck on your journey to becoming an SFG Instructor!**