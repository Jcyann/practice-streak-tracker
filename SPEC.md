# Practice Streak Tracker - Specification

## Project Overview
- **Name:** Practice Streak Tracker
- **Type:** Single-page web app (HTML/CSS/JS)
- **Purpose:** Help music students build consistent practice habits with streak tracking, goals, and gamification
- **Target Users:** Jason's lesson students and potential students

## UI/UX Specification

### Layout Structure
- **Header:** App title + current streak display (prominent)
- **Main Section:** Calendar/grid showing practice days
- **Stats Panel:** Current streak, longest streak, total sessions, practice time
- **Action Area:** Log practice button + quick duration presets
- **Footer:** TuneVault link + Venmo for tips

### Visual Design
- **Color Palette:**
  - Background: #1a1a2e (deep navy)
  - Card/Panel: #16213e (dark blue)
  - Accent: #e94560 (warm red - for streaks/fire)
  - Secondary: #0f3460 (medium blue)
  - Text: #eaeaea (off-white)
  - Success: #4ecca3 (mint green)
- **Typography:**
  - Headings: 'Bitter' (serif, warm)
  - Body: 'Nunito' (rounded, friendly)
- **Effects:**
  - Streak flame animation when streak > 3 days
  - Confetti on new streak records
  - Smooth transitions on hover

### Components
1. **Streak Display:** Large number with flame icon, animated
2. **Calendar Grid:** Month view with colored dots for practice days
3. **Stats Cards:** Grid of 4 cards (current streak, best streak, total sessions, total time)
4. **Log Button:** Big CTA button with "+1 Practice" text
5. **Quick Duration Buttons:** 15min, 30min, 45min, 60min presets
6. **Achievement Badges:** Little icons for milestones (7-day, 30-day, 100 sessions)

## Functionality Specification

### Core Features
1. **Log Practice Session:**
   - Click "Log Practice" to add today's session
   - Select duration (default: 30 min)
   - Timestamp saved automatically
   
2. **Streak Tracking:**
   - Current streak: consecutive days practiced
   - Resets if a day is missed (based on local time)
   - Longest streak: all-time record

3. **Calendar View:**
   - Show current month
   - Green dots on days with practice
   - Click day to see details (duration, time logged)

4. **Statistics:**
   - Total sessions (all time)
   - Total practice time (hours)
   - Current streak (days)
   - Longest streak (days)

5. **Data Persistence:**
   - localStorage for all data
   - Export data as JSON

### User Flow
1. User visits page → sees streak + calendar
2. Clicks "Log Practice" → enters duration → saved
3. Streak updates, calendar updates, confetti if new record
4. Can view history by clicking calendar days

### Edge Cases
- First visit: show onboarding, streak = 0
- Missed a day: streak resets to 0, show encouragement message
- Multiple sessions same day: count as 1 day for streak, sum time for total

## Acceptance Criteria
- [ ] Streak counter displays correctly
- [ ] Calendar shows practice days with colored dots
- [ ] Log practice saves to localStorage
- [ ] Streak resets correctly when day missed
- [ ] Stats calculate correctly
- [ ] Mobile responsive
- [ ] Works offline (no external API calls except fonts)
- [ ] TuneVault link in footer

## Success Metrics
- Tracks practice consistently
- Motivates through streak/achievements
- Integrates with TuneVault ecosystem