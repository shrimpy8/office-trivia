# The Office Trivia Quiz App - Implementation Plan

## Overview
This document provides a comprehensive implementation plan for building a trivia quiz practice app for "The Office" TV show. The app will be a single-page HTML/JavaScript application that runs entirely in the browser with no backend required.

---

## ARTIFACT 1: HIGH-LEVEL TECHNICAL SOLUTION PLAN

### 1. Architecture Overview

#### Component Breakdown
- Single HTML page with embedded CSS and JavaScript
- File upload interface for loading questions
- Quiz display area (question, multiple choice options)
- Answer feedback system (correct/incorrect indication)
- Progress tracker (question X of Y)
- Results summary screen (score, performance breakdown)
- Session reset functionality

#### Data Flow
1. User uploads .txt file → JavaScript reads file
2. Parse text file into question objects → Store in memory
3. Display first question → User selects answer
4. Record answer → Show feedback → Move to next question
5. After all questions → Calculate score → Display results
6. User can review answers or start new session

#### Visual Diagram
```
[File Upload] → [Parse Questions] → [Quiz Engine]
                                          ↓
                                    [Current Question]
                                          ↓
                                    [User Answer]
                                          ↓
                                    [Record & Feedback]
                                          ↓
                                    [Next Question] → Loop
                                          ↓
                                    [Results Summary]
```

### 2. Core Technical Decisions

#### Backend Needed?
**No** - Everything runs in the browser using JavaScript. No data persistence required between sessions. File reading handled by FileReader API.

#### Database Needed?
**No** - Questions stored temporarily in browser memory during quiz session. No need to save historical performance data. Ephemeral session-based approach.

#### Authentication Needed?
**None** - Single-user, local application. No user accounts or data sharing.

#### State Management Needed?
**Local component state sufficient** - Track: current question index, user answers array, question bank. Simple JavaScript variables/objects are adequate. No complex state coordination required.

#### Key Third-Party Services
**None** - Fully self-contained application. No external API calls. No CDN dependencies (inline everything).

### 3. Data Models

#### Question Object Structure
```javascript
{
  question: "What is Michael Scott's middle name?",
  options: ["Gary", "Kurt", "James", "Richard"],
  correctAnswer: 0, // index of correct option
  category: "Characters" // optional
}
```

#### Session State
```javascript
{
  questions: [], // array of question objects
  currentQuestionIndex: 0,
  userAnswers: [], // array of selected answer indices
  sessionComplete: false
}
```

#### Results Data
```javascript
{
  totalQuestions: 20,
  correctAnswers: 15,
  percentage: 75,
  answerDetails: [
    {
      question: "...",
      userAnswer: 2,
      correctAnswer: 1,
      isCorrect: false
    }
  ]
}
```

### 4. Potential Challenges

1. **File Format Parsing**: Users may have inconsistent formatting in their .txt files. Need clear format specification and robust parsing that handles variations.

2. **Question Randomization**: Deciding whether to randomize question order and/or answer options. Could affect practice effectiveness but adds complexity.

3. **Progress Persistence**: If user accidentally closes browser, all progress lost. Consider warning messages or localStorage fallback.

4. **Mobile Responsiveness**: Quiz needs to work on phone screens for practice anywhere, but CSS must be simple enough to maintain.

5. **Answer Review Experience**: Showing all questions with correct/incorrect answers at end could be overwhelming with many questions. Need clear, scannable results format.

---

## ARTIFACT 2: IMPLEMENTATION PLAN

### Phase 1: Core File Upload & Question Display

**Objective**: Establish the foundation - load questions and display the first one

**User Value**: User can upload their question file and see the first question appear

**Scope:**
- File upload input with clear instructions
- Parse .txt file in specific format (documented)
- Display single question with 4 multiple choice options as clickable buttons
- Show question number (e.g., "Question 1 of 20")
- Basic styling for readability

**NOT Included:**
- Answer validation or feedback
- Navigation between questions
- Score tracking
- Results screen

**Dependencies**: None (first phase)

**Acceptance Criteria:**
1. User can click "Choose File" button and select a .txt file
2. After file loads, first question displays with exactly 4 answer options
3. Question counter shows "Question 1 of X" where X is total questions
4. File format errors show clear error message
5. Page has clean, readable layout

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Upload a sample .txt file with 5+ questions
- [ ] Verify first question displays correctly with all 4 options
- [ ] Verify question counter shows correct total
- [ ] Try uploading an incorrectly formatted file and verify error handling

ITERATION GUIDANCE - If you need to iterate, focus on:
- File parsing robustness (handle extra spaces, blank lines)
- Clear error messages for invalid formats
- Visual hierarchy (question prominent, options clear)

**Estimated Complexity**: Simple

---

### Phase 2: Answer Selection & Navigation

**Objective**: Allow users to select answers and move through all questions

**User Value**: User can take the complete quiz from start to finish

**Scope:**
- Clickable answer buttons with visual feedback (highlight selected)
- "Next Question" button (disabled until answer selected)
- Navigate through all questions sequentially
- Prevent going back (simulates real quiz conditions)
- Store user's selected answer for each question
- Final question shows "Finish Quiz" instead of "Next"

**NOT Included:**
- Showing if answer is correct/incorrect
- Score calculation
- Results summary
- Question randomization

**Dependencies**: Phase 1 must be complete

**Acceptance Criteria:**
1. Clicking an answer option visually highlights it
2. "Next" button only enables after selecting an answer
3. Can navigate through all questions to the end
4. Last question shows "Finish Quiz" button
5. Cannot return to previous questions

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Select answer for question 1, verify "Next" button becomes enabled
- [ ] Click "Next" and verify question 2 appears
- [ ] Complete entire quiz, verify "Finish Quiz" appears on last question
- [ ] Verify cannot skip questions without selecting answer

ITERATION GUIDANCE - If you need to iterate, focus on:
- Visual feedback for selected answers (clear highlighting)
- Button state management (disabled/enabled states)
- Edge cases (last question behavior)

**Estimated Complexity**: Simple

---

### Phase 3: Immediate Answer Feedback

**Objective**: Show whether each answer is correct or incorrect immediately after selection

**User Value**: User learns from mistakes in real-time during practice

**Scope:**
- After selecting answer, immediately show if correct (green) or incorrect (red)
- If incorrect, highlight the correct answer in green
- Brief pause (1.5 seconds) before "Next" button appears to review
- Show simple "Correct!" or "Incorrect" message
- Visual distinction between selected answer and correct answer

**NOT Included:**
- Detailed explanations for answers
- Score display during quiz
- Option to skip feedback

**Dependencies**: Phase 2 must be complete

**Acceptance Criteria:**
1. Clicking answer immediately shows green (correct) or red (incorrect)
2. If incorrect, correct answer also highlights in green
3. "Next" button appears after 1.5 second delay
4. Feedback message displays clearly ("Correct!" or "Incorrect!")
5. Can still proceed to next question normally

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Answer question correctly, verify green highlight and "Correct!" message
- [ ] Answer question incorrectly, verify red highlight on your answer
- [ ] Verify correct answer shows in green when you're wrong
- [ ] Verify 1.5 second delay before "Next" button appears
- [ ] Complete quiz with mix of correct/incorrect answers

ITERATION GUIDANCE - If you need to iterate, focus on:
- Timing of feedback display (not too fast or slow)
- Color contrast for accessibility
- Clear visual distinction between user answer and correct answer

**Estimated Complexity**: Medium

---

### Phase 4: Score Tracking & Results Screen

**Objective**: Calculate and display comprehensive results after quiz completion

**User Value**: User sees their performance metrics and can identify areas to improve

**Scope:**
- Track correct/incorrect answers throughout quiz
- After "Finish Quiz", display results summary screen:
  - Total score (e.g., "15/20 - 75%")
  - Percentage score with visual indicator (progress bar or gauge)
  - List of all questions with:
    - Question text (truncated if long)
    - User's answer
    - Correct answer
    - ✓ or ✗ icon
- "Start New Quiz" button to reset and upload new file

**NOT Included:**
- Performance analytics over multiple sessions
- Export results
- Question filtering by correct/incorrect

**Dependencies**: Phase 3 must be complete

**Acceptance Criteria:**
1. Results screen shows exact score (X/Y format)
2. Percentage score displays with visual indicator
3. All questions listed with user answer vs. correct answer
4. Clear visual distinction between correct and incorrect answers
5. "Start New Quiz" button resets app to initial state

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Complete quiz, verify score calculation is accurate
- [ ] Verify all questions appear in results with correct details
- [ ] Check that correct answers show ✓ and incorrect show ✗
- [ ] Click "Start New Quiz" and verify complete reset
- [ ] Upload new file and verify fresh quiz starts

ITERATION GUIDANCE - If you need to iterate, focus on:
- Results screen layout (avoid overwhelming with too much info)
- Score visualization (make percentage prominent)
- Mobile scrolling through results list

**Estimated Complexity**: Medium

---

### Phase 5: Enhanced Results & Question Review

**Objective**: Provide detailed review capability with filtering options

**User Value**: User can focus on questions they got wrong for targeted study

**Scope:**
- Filter toggle on results screen: "All Questions" / "Incorrect Only"
- Expand/collapse for each question to show all 4 options
- Expanded view shows:
  - All answer options
  - Visual indicator of which was correct
  - Which option user selected (if different)
- Color coding: user's incorrect answer (red), correct answer (green)
- Question numbering preserved from original quiz order

**NOT Included:**
- Notes or bookmarking specific questions
- Exporting results
- Performance comparison across sessions

**Dependencies**: Phase 4 must be complete

**Acceptance Criteria:**
1. Toggle between "All Questions" and "Incorrect Only" views
2. Each question can expand to show all 4 options
3. Correct answer clearly marked in expanded view
4. User's selected answer clearly indicated if incorrect
5. Collapsed view shows just question and ✓/✗ status

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Complete quiz with some incorrect answers
- [ ] Toggle to "Incorrect Only" and verify only wrong answers show
- [ ] Expand a question and verify all 4 options visible
- [ ] Verify correct answer highlighted in green
- [ ] Verify your incorrect answer highlighted in red
- [ ] Collapse and re-expand questions

ITERATION GUIDANCE - If you need to iterate, focus on:
- Expand/collapse animation smoothness
- Clear visual hierarchy in expanded view
- Filter toggle responsiveness

**Estimated Complexity**: Medium

---

### Phase 6: Quiz Settings & Customization

**Objective**: Add configuration options for different practice modes

**User Value**: User can customize quiz experience based on study needs

**Scope:**
- Settings panel before quiz starts (after file upload):
  - Toggle: Randomize question order (on/off)
  - Toggle: Randomize answer options (on/off)
  - Toggle: Show immediate feedback (on/off)
  - Number input: Questions per session (default: all, max: total in file)
- Settings persist during session but reset on new file upload
- If feedback disabled, no green/red highlighting until results screen
- Subset selection randomly picks N questions from total pool

**NOT Included:**
- Saving settings preferences
- Timer/time limit options
- Question categories/filtering before quiz

**Dependencies**: Phase 5 must be complete

**Acceptance Criteria:**
1. Settings panel appears after file upload, before quiz starts
2. All toggle switches work and show clear on/off states
3. Question limit input validates (1 to total questions)
4. Randomization options work as expected
5. Starting quiz with settings applied works correctly

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Upload file, verify settings panel appears
- [ ] Enable question randomization, verify questions not in order
- [ ] Enable answer randomization, verify options shuffle
- [ ] Disable immediate feedback, verify no highlighting during quiz
- [ ] Set question limit to 5, verify only 5 questions in quiz
- [ ] Complete quiz and verify results still show correctly

ITERATION GUIDANCE - If you need to iterate, focus on:
- Settings UI clarity (labels, descriptions)
- Validation of question limit input
- Ensuring randomization doesn't break anything

**Estimated Complexity**: Medium

---

### Phase 7: File Format Documentation & Sample Generator

**Objective**: Help users create properly formatted question files

**User Value**: User doesn't struggle with file formatting errors

**Scope:**
- Collapsible "File Format Help" section on main screen:
  - Clear specification of required format
  - Example showing 2-3 sample questions
  - Common formatting mistakes to avoid
- "Download Sample File" button that generates example .txt file
- Enhanced error messages that reference format requirements
- Sample file contains 10 The Office questions in correct format

**NOT Included:**
- Drag-and-drop file upload
- Support for other file formats (JSON, CSV)
- In-app question editor

**Dependencies**: Phase 1 (can be added anytime after)

**Acceptance Criteria:**
1. Help section clearly explains format requirements
2. Example in help section matches actual required format
3. "Download Sample File" generates valid .txt file
4. Sample file contains 10 working The Office questions
5. Error messages reference format help when parsing fails

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Click help section, verify format clearly explained
- [ ] Download sample file and verify it loads successfully
- [ ] Create your own file following format, verify it works
- [ ] Intentionally break format, verify helpful error message
- [ ] Verify sample questions are The Office themed

ITERATION GUIDANCE - If you need to iterate, focus on:
- Clarity of format explanation (test with non-technical user)
- Quality of sample questions (accurate Office trivia)
- Error message helpfulness

**Estimated Complexity**: Simple

---

### Phase 8: Progress Indicator & Session Stats

**Objective**: Show real-time progress and running statistics during quiz

**User Value**: User sees how they're performing as they practice

**Scope:**
- Progress bar showing completion percentage (visual bar at top)
- Running score display: "Current Score: 12/15 (80%)"
- Questions remaining counter
- Stats update after each answer (if immediate feedback enabled)
- Visual progress bar fills green as quiz progresses
- Stats summary shows above current question

**NOT Included:**
- Time tracking/timer
- Streak tracking (consecutive correct)
- Performance predictions

**Dependencies**: Phase 4 must be complete

**Acceptance Criteria:**
1. Progress bar visible at top of quiz screen
2. Progress bar fills proportionally as questions completed
3. Running score updates after each question answered
4. Questions remaining counter accurate
5. All stats visible but not distracting from questions

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Start quiz, verify progress bar at 0%
- [ ] Answer first question, verify progress bar updates
- [ ] Check running score updates correctly after each answer
- [ ] Verify questions remaining counter decrements
- [ ] Complete quiz and verify progress bar reaches 100%

ITERATION GUIDANCE - If you need to iterate, focus on:
- Progress bar visibility (prominent but not intrusive)
- Stats placement (doesn't interfere with question reading)
- Mobile layout of progress elements

**Estimated Complexity**: Simple

---

### Phase 9: Keyboard Shortcuts & Accessibility

**Objective**: Improve usability with keyboard navigation and accessibility features

**User Value**: User can practice more efficiently, especially for speed drills

**Scope:**
- Keyboard shortcuts:
  - 1, 2, 3, 4 keys to select answer options A, B, C, D
  - Enter/Space to confirm and move to next question
  - Escape to open/close help section
- ARIA labels for screen readers
- Focus indicators for keyboard navigation
- Skip to main content link
- High contrast mode toggle

**NOT Included:**
- Custom keyboard shortcut configuration
- Voice control
- Full screen reader optimization

**Dependencies**: Any previous phase (can be added anytime)

**Acceptance Criteria:**
1. Number keys 1-4 select corresponding answer options
2. Enter key advances to next question (when enabled)
3. All interactive elements keyboard accessible
4. Focus indicators visible on all focusable elements
5. High contrast toggle switches successfully

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Start quiz, use only keyboard to complete (no mouse)
- [ ] Press 1-4 to select answers, Enter to advance
- [ ] Tab through all elements, verify focus visible
- [ ] Toggle high contrast mode, verify readability
- [ ] Test with screen reader if available

ITERATION GUIDANCE - If you need to iterate, focus on:
- Keyboard shortcut discoverability (show hints on screen)
- Focus indicator visibility
- Tab order logic

**Estimated Complexity**: Medium

---

### Phase 10: Polish & Offline Capability

**Objective**: Final refinements for professional appearance and reliability

**User Value**: User has a polished, reliable app that works anywhere

**Scope:**
- Refined visual design:
  - Professional color scheme (The Office themed: dunder mifflin blue/grey)
  - Smooth transitions and animations
  - Consistent spacing and typography
  - Responsive design for mobile/tablet/desktop
- Offline capability:
  - All code inline in single HTML file (no external dependencies)
  - Works without internet connection
  - LocalStorage backup of current session (recoverable if browser closed)
- Loading states and micro-interactions
- Final testing and bug fixes

**NOT Included:**
- Installation as PWA
- Multi-file upload
- Social sharing features

**Dependencies**: All previous phases should be complete

**Acceptance Criteria:**
1. App works completely offline (airplane mode test)
2. Visual design consistent across all screens
3. Responsive layout works on mobile and desktop
4. If browser closes mid-quiz, session recoverable on reopen
5. All animations smooth, no janky interactions

**Testing Checkpoint:**

TESTING INSTRUCTIONS - After generation, test the following:
- [ ] Turn off WiFi, verify app still works
- [ ] Test on mobile device, verify layout adapts
- [ ] Close browser mid-quiz, reopen, verify session restored
- [ ] Complete full quiz workflow, verify polish throughout
- [ ] Test with large question file (50+ questions)

ITERATION GUIDANCE - If you need to iterate, focus on:
- Mobile responsiveness (this is important!)
- Animation performance (smooth, not choppy)
- Session recovery reliability

**Estimated Complexity**: Complex

---

## ARTIFACT 3: AI GENERATION PROMPTS

### PHASE 1: Core File Upload & Question Display

**CONTEXT:**
This is the foundation of a trivia quiz practice app for "The Office" TV show. We're building a single-page HTML/JavaScript application that runs entirely in the browser with no backend.

**BUILD REQUEST:**
Create a self-contained HTML file with embedded CSS and JavaScript that allows users to upload a text file containing quiz questions and displays the first question with multiple choice options.

**TECHNICAL REQUIREMENTS:**
- Framework: Vanilla JavaScript (ES6+), HTML5, CSS3
- Single file architecture (all code inline)
- Key Features:
  1. File input element using FileReader API to load .txt files
  2. Text parser that converts file contents into question objects
  3. Display first question with 4 multiple-choice answer buttons
  4. Question counter showing current position (e.g., "Question 1 of 20")
  5. Error handling for invalid file formats

**FILE FORMAT SPECIFICATION:**
The .txt file should follow this format:
```
Q: [Question text]
A: [Option A]
B: [Option B]
C: [Option C]
D: [Option D]
ANSWER: [A, B, C, or D]

[blank line between questions]
```

**UI/UX REQUIREMENTS:**
1. Clean, centered layout with clear visual hierarchy
2. Large, readable question text (at least 18px font size)
3. Four answer buttons stacked vertically with hover effects
4. File upload button prominent at top before quiz starts
5. Question counter displayed clearly above question
6. Simple color scheme (greys and blues for readability)

**FUNCTIONAL REQUIREMENTS:**
1. Parse uploaded .txt file and validate format
2. Create array of question objects with structure:
   ```javascript
   {
     question: string,
     options: [string, string, string, string],
     correctAnswer: number (0-3 index)
   }
   ```
3. Display first question immediately after successful file load
4. Show clear error message if file format is invalid
5. Store all questions in memory for the session

**EXPLICITLY EXCLUDE:**
- Answer selection functionality (just display, not interactive yet)
- Navigation between questions
- Score tracking
- Results screen
- Backend or database connections

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Click a file upload button and select a .txt file from their computer
2. See the first question display with exactly 4 answer options labeled A, B, C, D
3. See a counter like "Question 1 of 20" showing total questions loaded
4. See a clear error message if the file format doesn't match the specification
5. View a clean, readable layout that doesn't require scrolling to see the full question

---

### PHASE 2: Answer Selection & Navigation

**CONTEXT:**
Building on Phase 1 where we can load and display questions. Now we need to make the quiz interactive by allowing users to select answers and navigate through all questions sequentially.

**BUILD REQUEST:**
Enhance the existing HTML file to make answer buttons clickable with visual feedback, add a "Next Question" button, and implement sequential navigation through all questions until the quiz is complete.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Click event listeners on all answer buttons
  2. Visual state change when answer is selected (highlight/active state)
  3. "Next Question" button that starts disabled
  4. Enable "Next" button only after answer selection
  5. Store user's selected answer in an array
  6. Increment question index and display next question
  7. Change "Next Question" to "Finish Quiz" on last question
  8. Prevent navigation backwards (enforce sequential flow)

**UI/UX REQUIREMENTS:**
1. Selected answer button has distinct visual state (darker background, border change)
2. "Next Question" button appears below answer options
3. Disabled button state visually distinct (grayed out, no pointer cursor)
4. Only one answer selectable at a time (clicking new answer deselects previous)
5. Smooth transition when question changes (fade or simple replace)
6. "Finish Quiz" button on last question styled slightly differently (e.g., different color)

**FUNCTIONAL REQUIREMENTS:**
1. Track current question index (starts at 0)
2. Store user answers in array: `userAnswers[questionIndex] = selectedOptionIndex`
3. When answer clicked:
   - Update visual state of buttons (remove previous selection, highlight new)
   - Enable "Next" button
   - Store answer index
4. When "Next" clicked:
   - Increment question index
   - Reset answer button states to unselected
   - Disable "Next" button again
   - Display new question and options
   - Update question counter
5. On last question, clicking "Finish Quiz" triggers transition to results (placeholder for now)

**EXPLICITLY EXCLUDE:**
- Showing if answer is correct or incorrect
- Score calculation
- Results screen implementation (just console.log or alert "Quiz Complete" for now)
- Question randomization
- Timer functionality

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Click any of the 4 answer buttons and see it highlight/select
2. See the "Next Question" button become enabled only after selecting an answer
3. Click "Next" and see the next question appear with reset answer buttons
4. Navigate through all questions from first to last
5. See "Finish Quiz" button instead of "Next Question" on the final question
6. Complete the entire quiz without ability to go backwards

---

### PHASE 3: Immediate Answer Feedback

**CONTEXT:**
We now have a functional quiz where users can select answers and navigate through questions. Next, we add immediate visual feedback to show whether each answer is correct or incorrect, creating a learning-focused practice experience.

**BUILD REQUEST:**
Modify the existing quiz to provide instant visual feedback when an answer is selected, highlighting correct answers in green and incorrect answers in red, with a brief pause before allowing navigation to the next question.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Immediate feedback on answer selection (before clicking Next)
  2. Color coding: correct answer = green, incorrect = red
  3. If user wrong, also highlight the correct answer in green
  4. Display text message ("Correct!" or "Incorrect!")
  5. 1.5 second delay before showing "Next" button
  6. Disable answer buttons after selection (prevent changing answer)
  7. Track correctness for each question

**UI/UX REQUIREMENTS:**
1. Correct answer: green background (#4CAF50 or similar), white text
2. Incorrect answer: red background (#f44336 or similar), white text
3. Feedback message appears prominently above or below question
4. "Next" button fades in after 1.5 second delay
5. Answer buttons become non-interactive after selection (cursor: not-allowed)
6. Visual hierarchy: feedback should be obvious but not jarring

**FUNCTIONAL REQUIREMENTS:**
1. When answer button clicked:
   - Compare selected index with correctAnswer from question object
   - Apply green class if correct, red class if incorrect
   - If incorrect, also apply green class to correct answer button
   - Display "Correct!" or "Incorrect!" message
   - Disable all answer buttons (remove click listeners or add disabled state)
   - Start 1.5 second timer
2. After 1.5 seconds:
   - Show/enable "Next Question" button
   - Keep feedback colors visible
3. Extend userAnswers array to store objects:
   ```javascript
   {
     selected: number,
     correct: number,
     isCorrect: boolean
   }
   ```
4. When "Next" clicked:
   - Clear all feedback styling
   - Reset for next question

**EXPLICITLY EXCLUDE:**
- Detailed explanations for why answer is correct/incorrect
- Option to skip feedback and continue immediately
- Sound effects or animations beyond basic color changes
- Running score display during quiz

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Click an answer and immediately see it turn green (correct) or red (incorrect)
2. See the correct answer highlighted in green if they selected wrong answer
3. See a clear "Correct!" or "Incorrect!" text message
4. Wait approximately 1.5 seconds before the "Next" button appears
5. Be unable to change their answer after clicking (buttons disabled)
6. Proceed through the entire quiz with feedback on every question

---

### PHASE 4: Score Tracking & Results Screen

**CONTEXT:**
We have a functional quiz with immediate feedback. Now we need to calculate the final score and display comprehensive results when the user completes the quiz, showing their performance and reviewing all questions.

**BUILD REQUEST:**
Add score calculation throughout the quiz and create a results screen that displays after clicking "Finish Quiz", showing total score, percentage, and a detailed breakdown of all questions with answers.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Track correct answers count as quiz progresses
  2. Calculate percentage score (correct / total * 100)
  3. Results screen replaces quiz interface
  4. Display score prominently with visual indicator
  5. List all questions with user's answer vs. correct answer
  6. Visual indicators for correct (✓) and incorrect (✗) answers
  7. "Start New Quiz" button to reset everything

**UI/UX REQUIREMENTS:**
1. Results screen header with large score display: "Your Score: 15/20 (75%)"
2. Visual score indicator (progress bar, circular gauge, or similar)
3. Color-coded score: green (80%+), yellow (60-79%), red (<60%)
4. Scrollable list of all questions below score
5. Each question item shows:
   - Question number and text (truncate if very long)
   - "Your answer: [option text]"
   - "Correct answer: [option text]"
   - ✓ icon (green) if correct, ✗ icon (red) if incorrect
6. "Start New Quiz" button prominent at top and bottom of results
7. Clean, scannable layout for reviewing many questions

**FUNCTIONAL REQUIREMENTS:**
1. Maintain running total of correct answers:
   ```javascript
   let correctCount = 0;
   // increment when user answers correctly
   ```
2. When "Finish Quiz" clicked:
   - Calculate final score and percentage
   - Hide quiz interface
   - Show results screen
   - Build results list from questions array and userAnswers array
3. Results data structure:
   ```javascript
   {
     total: questions.length,
     correct: correctCount,
     percentage: (correctCount / total * 100).toFixed(1),
     details: questions.map((q, i) => ({
       question: q.question,
       userAnswer: q.options[userAnswers[i].selected],
       correctAnswer: q.options[q.correctAnswer],
       isCorrect: userAnswers[i].isCorrect
     }))
   }
   ```
4. "Start New Quiz" button resets:
   - Clear questions array
   - Clear userAnswers array
   - Reset question index to 0
   - Hide results screen
   - Show file upload interface

**EXPLICITLY EXCLUDE:**
- Filtering results (show all/incorrect only) - comes in Phase 5
- Exporting or saving results
- Comparing scores across multiple sessions
- Detailed analytics or insights

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Complete a quiz and see accurate score displayed (e.g., "15/20 - 75%")
2. See a visual representation of their score (progress bar or similar)
3. Scroll through all questions with their answer vs. the correct answer clearly shown
4. Easily distinguish correct answers (✓) from incorrect answers (✗)
5. Click "Start New Quiz" and return to the initial file upload screen with everything reset
6. Upload a new question file and start a fresh quiz

---

### PHASE 5: Enhanced Results & Question Review

**CONTEXT:**
We have a functional results screen showing all questions. Now we'll add filtering and expand/collapse functionality so users can focus on questions they got wrong and review all answer options for deeper learning.

**BUILD REQUEST:**
Enhance the results screen with a filter toggle to show only incorrect answers, and add expand/collapse capability for each question to display all 4 answer options with clear indication of which was correct and which the user selected.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Toggle button: "All Questions" / "Incorrect Only"
  2. Filter results list based on toggle state
  3. Each question item clickable to expand/collapse
  4. Expanded view shows all 4 original options
  5. Highlight correct answer in green in expanded view
  6. Highlight user's incorrect answer in red (if applicable)
  7. Maintain original question numbering even when filtered

**UI/UX REQUIREMENTS:**
1. Filter toggle at top of results (button or segmented control style)
2. Active filter state visually distinct
3. Collapsed question items show:
   - Question number and text
   - ✓ or ✗ icon
   - Expand indicator (chevron/arrow icon)
4. Expanded question items show:
   - All 4 options (A, B, C, D with full text)
   - Correct answer with green background or checkmark icon
   - User's answer with red background if incorrect
   - Clear labeling: "Correct Answer" and "Your Answer"
5. Smooth expand/collapse animation (max-height transition or similar)
6. Cursor indicates clickable items (pointer on hover)

**FUNCTIONAL REQUIREMENTS:**
1. Filter toggle click handler:
   ```javascript
   filterState = 'all' | 'incorrect';
   // Re-render results list based on state
   ```
2. When "Incorrect Only" selected:
   - Filter results.details array: `details.filter(d => !d.isCorrect)`
   - Update display but keep original question numbers
   - Show count: "Showing 5 incorrect answers"
3. Question item click handler:
   - Toggle expanded state for that item
   - If expanding: render all 4 options
   - Apply appropriate styling to correct/incorrect options
4. Expanded view structure:
   ```javascript
   options.forEach((option, index) => {
     let classes = [];
     if (index === correctAnswer) classes.push('correct');
     if (index === userAnswer && !isCorrect) classes.push('incorrect');
     // render with classes
   });
   ```

**EXPLICITLY EXCLUDE:**
- Adding notes or comments to questions
- Bookmarking/flagging questions for later
- Printing or exporting results
- Statistics about question difficulty

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Toggle between "All Questions" and "Incorrect Only" views on results screen
2. See only the questions they got wrong when "Incorrect Only" is selected
3. Click any question to expand and see all 4 answer options
4. Clearly identify which option was correct (green highlighting)
5. Clearly identify which option they selected if it was wrong (red highlighting)
6. Collapse expanded questions by clicking again
7. See original question numbers maintained even when filtering (e.g., questions 3, 7, 12 when showing incorrect only)

---

### PHASE 6: Quiz Settings & Customization

**CONTEXT:**
We have a complete quiz with results and review capabilities. Now we'll add configuration options that allow users to customize their practice experience - randomizing questions, limiting quiz length, and controlling feedback display.

**BUILD REQUEST:**
Add a settings panel that appears after file upload but before the quiz starts, allowing users to configure randomization options, set question limits, and toggle immediate feedback on/off.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Settings panel UI displayed after successful file upload
  2. Toggle switches for: randomize questions, randomize answers, show immediate feedback
  3. Number input for questions per session (1 to total available)
  4. "Start Quiz" button to begin with selected settings
  5. Apply settings to quiz behavior
  6. Random selection of N questions if limit set
  7. Conditional feedback logic based on settings

**UI/UX REQUIREMENTS:**
1. Settings panel appears between file upload and quiz start
2. Clear section header: "Quiz Settings"
3. Toggle switches with labels:
   - "Randomize Question Order"
   - "Randomize Answer Options"
   - "Show Immediate Feedback"
4. Number input with label: "Number of Questions" (default: all)
5. Input validation: min=1, max=total questions in file
6. "Start Quiz" button prominent at bottom
7. Settings displayed in clean, form-like layout
8. Mobile-friendly toggle switches (not tiny checkboxes)

**FUNCTIONAL REQUIREMENTS:**
1. Settings state object:
   ```javascript
   const quizSettings = {
     randomizeQuestions: false,
     randomizeAnswers: false,
     showFeedback: true,
     questionLimit: null // null = all questions
   };
   ```
2. After file loaded successfully:
   - Display settings panel
   - Set question limit input max to questions.length
   - Set default value to questions.length
3. When "Start Quiz" clicked:
   - Store settings values
   - If randomizeQuestions: shuffle questions array
   - If questionLimit < total: randomly select N questions
   - If randomizeAnswers: shuffle options array for each question (track correct answer index)
   - Begin quiz
4. During quiz:
   - If showFeedback = false:
     - Don't show green/red highlighting
     - Don't show "Correct!"/"Incorrect!" message
     - Show "Next" button immediately
     - Still track answers for results
   - If randomizeAnswers: shuffle current question's options before display
5. Settings reset when new file uploaded

**EXPLICITLY EXCLUDE:**
- Saving settings preferences between sessions
- Timer or time limit per question
- Category filtering (if questions had categories)
- Difficulty levels

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Upload a file and see settings panel before quiz starts
2. Toggle "Randomize Question Order" and verify questions appear in random order
3. Toggle "Randomize Answer Options" and verify A/B/C/D options shuffle for each question
4. Disable "Show Immediate Feedback" and verify no green/red colors during quiz
5. Set question limit to 10 (if file has 20+) and verify only 10 questions in quiz
6. Start quiz with all settings combinations and verify they work correctly
7. Complete quiz and see results still display accurately regardless of settings

---

### PHASE 7: File Format Documentation & Sample Generator

**CONTEXT:**
Users may struggle with creating properly formatted question files. This phase adds helpful documentation and generates a sample file so users can see the exact format required and have a working example.

**BUILD REQUEST:**
Add an expandable help section that documents the required file format with examples, and create a "Download Sample File" button that generates a valid .txt file with 10 The Office trivia questions.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Collapsible help section on main screen (before file upload)
  2. Clear format specification with code block styling
  3. Example showing 2-3 sample questions in correct format
  4. List of common formatting mistakes
  5. "Download Sample File" button
  6. Generate .txt file dynamically using Blob and download
  7. Enhanced error messages that reference format help

**UI/UX REQUIREMENTS:**
1. "File Format Help" section with expand/collapse control
2. Collapsed state shows "📄 File Format Help (Click to expand)"
3. Expanded state shows:
   - Format specification in monospace font
   - Visual example with clear labeling
   - Common mistakes list
   - "Download Sample File" button prominent
4. Code-block styling for format specification (gray background, monospace)
5. Help section positioned near file upload button
6. Error messages now include: "See File Format Help above for details"

**FUNCTIONAL REQUIREMENTS:**
1. Help section toggle:
   ```javascript
   let helpExpanded = false;
   // Click handler toggles visibility
   ```
2. Sample file content - array of 10 The Office questions:
   ```javascript
   const sampleQuestions = [
     {
       question: "What is Michael Scott's middle name?",
       options: ["Gary", "Kurt", "Jeffrey", "Richard"],
       answer: "A"
     },
     // ... 9 more questions
   ];
   ```
3. Generate properly formatted text:
   ```javascript
   let fileContent = '';
   sampleQuestions.forEach(q => {
     fileContent += `Q: ${q.question}\n`;
     fileContent += `A: ${q.options[0]}\n`;
     fileContent += `B: ${q.options[1]}\n`;
     fileContent += `C: ${q.options[2]}\n`;
     fileContent += `D: ${q.options[3]}\n`;
     fileContent += `ANSWER: ${q.answer}\n\n`;
   });
   ```
4. Download functionality:
   ```javascript
   const blob = new Blob([fileContent], { type: 'text/plain' });
   const url = URL.createObjectURL(blob);
   const a = document.createElement('a');
   a.href = url;
   a.download = 'the-office-trivia-sample.txt';
   a.click();
   ```
5. Update error handling to include help reference

**EXPLICITLY EXCLUDE:**
- In-app question editor/builder
- Support for other file formats (CSV, JSON)
- Drag-and-drop file upload
- File format auto-detection and conversion

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Click "File Format Help" and see it expand with clear documentation
2. Read format specification with visual example
3. See list of common formatting mistakes
4. Click "Download Sample File" and receive a valid .txt file
5. Upload the downloaded sample file successfully and start quiz
6. Get helpful error messages that reference the help section when upload fails
7. Create their own question file following the format and upload successfully

---

### PHASE 8: Progress Indicator & Session Stats

**CONTEXT:**
We have a fully functional quiz. Now we'll add real-time progress tracking and running statistics that show users how they're performing as they take the quiz, enhancing the practice experience.

**BUILD REQUEST:**
Add a visual progress bar at the top of the quiz screen and display running statistics (current score, questions remaining) that update after each question is answered.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Progress bar element (0-100% width)
  2. Running score counter (updates after each answer if feedback enabled)
  3. Questions remaining counter
  4. Progress percentage calculation
  5. Smooth progress bar animation
  6. Stats section above question

**UI/UX REQUIREMENTS:**
1. Progress bar at top of quiz screen:
   - Full-width horizontal bar
   - Green fill color (#4CAF50)
   - Light gray background
   - 4-6px height
   - Smooth CSS transition when width changes
2. Stats section below progress bar:
   - "Current Score: 12/15 (80%)" - only if feedback enabled
   - "Questions Remaining: 5"
   - Centered or right-aligned
   - Medium font size (14-16px)
   - Updates immediately after answering
3. Fixed position at top (doesn't scroll with content)
4. Minimal, non-distracting design

**FUNCTIONAL REQUIREMENTS:**
1. Progress calculation:
   ```javascript
   const progressPercent = ((currentQuestionIndex + 1) / totalQuestions) * 100;
   ```
2. Update progress bar after each question:
   ```javascript
   progressBar.style.width = progressPercent + '%';
   ```
3. Track and display running score:
   ```javascript
   const answeredCount = currentQuestionIndex + 1;
   const scoreText = `${correctCount}/${answeredCount} (${percentage}%)`;
   ```
4. Questions remaining:
   ```javascript
   const remaining = totalQuestions - (currentQuestionIndex + 1);
   ```
5. Only show running score if settings.showFeedback is true
6. Always show progress bar and questions remaining
7. Initialize all displays when quiz starts

**EXPLICITLY EXCLUDE:**
- Timer/time tracking
- Estimated time remaining
- Streak tracking (consecutive correct answers)
- Performance predictions

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. See progress bar at 0% when quiz starts
2. Watch progress bar fill smoothly after each question (e.g., 5%, 10%, 15%)
3. See running score update after each answer if feedback is enabled
4. See accurate questions remaining counter that decrements
5. Reach 100% progress on the last question
6. View all progress elements clearly on mobile devices
7. Take quiz without progress indicators being distracting

---

### PHASE 9: Keyboard Shortcuts & Accessibility

**CONTEXT:**
The quiz is fully functional with mouse/touch input. Now we'll add keyboard navigation for power users and implement accessibility features for screen reader users and those who need high contrast.

**BUILD REQUEST:**
Implement keyboard shortcuts for answering questions and navigation, add ARIA labels for screen readers, ensure full keyboard accessibility, and create a high contrast mode toggle.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Keyboard event listeners for number keys and Enter
  2. Tab navigation through all interactive elements
  3. Focus indicators on all focusable elements
  4. ARIA labels on all buttons and interactive elements
  5. ARIA live regions for dynamic content
  6. High contrast mode CSS
  7. Toggle for high contrast mode

**UI/UX REQUIREMENTS:**
1. Keyboard shortcuts help text:
   - Small text below question: "Use 1-4 to select answers, Enter to continue"
   - Can be toggled on/off
2. Focus indicators:
   - 2-3px solid border on focused elements
   - High contrast color (blue #0066CC)
   - Visible on all buttons and interactive elements
3. High contrast mode:
   - Black text on white background
   - High contrast borders (pure black)
   - Strong color differences (no subtle grays)
   - Toggle button in top-right corner
4. Skip to main content link (appears on tab focus)

**FUNCTIONAL REQUIREMENTS:**
1. Keyboard event handlers:
   ```javascript
   document.addEventListener('keydown', (e) => {
     if (e.key === '1' || e.key === '2' || e.key === '3' || e.key === '4') {
       const index = parseInt(e.key) - 1;
       selectAnswer(index);
     }
     if (e.key === 'Enter' && nextButton.enabled) {
       nextQuestion();
     }
     if (e.key === 'Escape') {
       toggleHelp();
     }
   });
   ```
2. ARIA labels:
   ```html
   <button aria-label="Answer option A: [option text]">A: [option text]</button>
   <div role="status" aria-live="polite" id="feedback"></div>
   <div role="progressbar" aria-valuenow="20" aria-valuemin="0" aria-valuemax="100"></div>
   ```
3. Focus management:
   - Trap focus within modals/help section when open
   - Return focus to trigger element when closing
   - Focus first answer option when new question loads
4. High contrast mode:
   ```javascript
   const highContrastMode = false;
   toggleHighContrast() {
     document.body.classList.toggle('high-contrast');
     localStorage.setItem('highContrast', highContrastMode);
   }
   ```
5. Restore high contrast preference from localStorage

**EXPLICITLY EXCLUDE:**
- Custom keyboard shortcut configuration
- Voice control
- Complete WCAG AAA compliance (aim for AA)
- Screen reader-specific optimizations beyond basics

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Start quiz and press keys 1-4 to select answers without using mouse
2. Press Enter to advance to next question
3. Tab through all interactive elements with visible focus indicators
4. See keyboard shortcuts help text (with option to hide it)
5. Toggle high contrast mode and see clear visual difference
6. Use screen reader to navigate quiz (test with NVDA or VoiceOver if possible)
7. Complete entire quiz workflow using only keyboard

---

### PHASE 10: Polish & Offline Capability

**CONTEXT:**
This is the final phase. We'll refine the visual design with The Office theming, add smooth animations, ensure responsive design works perfectly on all devices, and implement session recovery using localStorage.

**BUILD REQUEST:**
Apply final polish with The Office themed design, add smooth transitions and micro-interactions, ensure complete offline functionality, implement session recovery using localStorage, and thoroughly test responsive design on mobile/tablet/desktop.

**TECHNICAL REQUIREMENTS:**
- Framework: Continue with vanilla JavaScript
- Key Features:
  1. Refined CSS with The Office color scheme
  2. CSS transitions on all interactive elements
  3. Responsive layout with media queries
  4. LocalStorage for session backup
  5. Session recovery on page load
  6. Loading states for file processing
  7. Micro-interactions (button press effects, hover states)
  8. Final bug fixes and edge case handling

**UI/UX REQUIREMENTS:**
1. Color scheme (The Office / Dunder Mifflin inspired):
   - Primary: #2B5C8A (Dunder Mifflin blue)
   - Secondary: #E8E8E8 (paper gray)
   - Accent: #D4AF37 (Dundie gold)
   - Success: #4CAF50
   - Error: #D32F2F
   - Background: #F5F5F5
2. Typography:
   - Headers: Sans-serif, bold
   - Body: Sans-serif, comfortable reading size (16px base)
   - Monospace for code/format examples
3. Animations and transitions:
   - Button hover: slight scale (1.02) and shadow
   - Answer selection: 200ms ease-in-out color transition
   - Question change: 300ms fade
   - Progress bar: 400ms width transition
   - Results expand/collapse: 300ms max-height
4. Responsive breakpoints:
   - Mobile: < 768px (stack elements, full-width buttons)
   - Tablet: 768-1024px (moderate spacing)
   - Desktop: > 1024px (max-width container)
5. Loading states:
   - Spinner during file parsing
   - Disabled state with cursor: wait

**FUNCTIONAL REQUIREMENTS:**
1. LocalStorage session backup:
   ```javascript
   // Save after each answer
   localStorage.setItem('quizSession', JSON.stringify({
     questions: questions,
     currentIndex: currentQuestionIndex,
     userAnswers: userAnswers,
     settings: quizSettings,
     timestamp: Date.now()
   }));
   
   // Restore on page load
   const savedSession = localStorage.getItem('quizSession');
   if (savedSession) {
     const session = JSON.parse(savedSession);
     // Check if session is recent (< 24 hours)
     if (Date.now() - session.timestamp < 86400000) {
       // Offer to resume: "Resume quiz from question X?"
     }
   }
   ```
2. Clear session on quiz completion
3. Responsive CSS:
   ```css
   @media (max-width: 768px) {
     /* Mobile styles */
     .answer-button { width: 100%; font-size: 14px; }
     .question { font-size: 18px; }
   }
   ```
4. Offline verification:
   - No external CDN dependencies
   - All resources inline
   - Manifest for PWA-like behavior (optional)
5. Edge case handling:
   - Empty file
   - Single question file
   - Very large files (50+ questions)
   - Malformed questions (missing options)

**EXPLICITLY EXCLUDE:**
- Progressive Web App (PWA) installation
- Service worker implementation
- Multi-file batch upload
- Social sharing or score posting
- Analytics or telemetry

**SUCCESS CRITERIA:**
The implementation should allow users to:
1. Disconnect from internet and verify app works completely offline
2. View app on mobile phone with comfortable, readable layout
3. Close browser mid-quiz, reopen, and see prompt to resume session
4. Experience smooth animations throughout (no janky transitions)
5. Complete quiz with 50+ questions without performance issues
6. See The Office themed design throughout the interface
7. Test all functionality on mobile, tablet, and desktop with consistent experience
8. Upload file and see loading indicator while parsing
9. Receive app as single HTML file that can be saved and used anywhere

---

## FINAL NOTES FOR AI GENERATION PLATFORMS

### General Guidance
- This is a single-file application - all HTML, CSS, and JavaScript should be in one file
- No external dependencies, CDNs, or frameworks beyond vanilla JavaScript
- Each phase builds incrementally - start simple and add complexity
- Test thoroughly at each phase before moving to the next
- Focus on functionality first, polish last

### Common Pitfalls to Avoid
- Don't use React, Vue, or other frameworks - keep it vanilla
- Don't add complexity not explicitly requested
- Don't skip the file format parsing logic - it's critical
- Don't forget mobile responsiveness in final phase
- Don't make assumptions about question file format beyond specification

### Testing Recommendations
- Create sample .txt file with 10-15 questions for testing
- Test on multiple browsers (Chrome, Firefox, Safari)
- Test on actual mobile device, not just browser responsive mode
- Test with edge cases: 1 question, 100 questions, malformed file
- Verify localStorage session recovery works correctly

### File Format Reminder
```
Q: What is Jim's full name?
A: Jim Halpert
B: James Halpert
C: Jimmy Halpert
D: James Duncan Halpert
ANSWER: D

Q: What city is Dunder Mifflin Scranton located in?
A: Scranton
B: Philadelphia  
C: New York
D: Pittsburgh
ANSWER: A
```

### Sample The Office Trivia Questions

Here are 10 sample questions you can use to create your initial test file:

1. **Q:** What is Michael Scott's middle name?
   - A: Gary  B: Kurt  C: Jeffrey  D: Richard
   - **ANSWER: A**

2. **Q:** What is the name of the company that buys Dunder Mifflin?
   - A: Staples  B: Sabre  C: Michael Scott Paper Company  D: Vance Refrigeration
   - **ANSWER: B**

3. **Q:** What vegetable does Kevin famously spill all over the office floor?
   - A: Carrots  B: Peas  C: His famous chili  D: Corn
   - **ANSWER: C**

4. **Q:** What is the name of Angela's cat that Dwight kills?
   - A: Sprinkles  B: Princess Lady  C: Garbage  D: Bandit
   - **ANSWER: A**

5. **Q:** What award does Michael Scott think is the highest honor?
   - A: Nobel Prize  B: Oscar  C: Dundie  D: Emmy
   - **ANSWER: C**

6. **Q:** Where did Jim and Pam get married?
   - A: Niagara Falls  B: Scranton  C: New York  D: Beach
   - **ANSWER: A**

7. **Q:** What is Dwight's position at Dunder Mifflin?
   - A: Regional Manager  B: Assistant Regional Manager  C: Assistant TO the Regional Manager  D: Sales Representative
   - **ANSWER: C**

8. **Q:** What is the name of Jan's candle company?
   - A: Jan's Candles  B: Serenity by Jan  C: Candle by Jan  D: Jan's Serenity
   - **ANSWER: B**

9. **Q:** What does Jim put Dwight's stapler in?
   - A: Jello  B: Pudding  C: Yogurt  D: Custard
   - **ANSWER: A**

10. **Q:** What is the name of the receptionist before Pam?
    - A: Kelly  B: Erin  C: Meredith  D: Phyllis
    - **ANSWER: B** (Note: This is a trick question - Erin replaced Pam when she became a saleswoman)

---

## Quick Start Guide

### For Developers Building This App

1. **Start with Phase 1**: Get file upload and basic display working first
2. **Test incrementally**: Complete and test each phase before moving to the next
3. **Use the prompts**: Copy the phase prompts directly into AI coding tools
4. **Keep it simple**: Don't over-engineer - vanilla JS is sufficient
5. **Test on real devices**: Mobile testing is critical for final phases

### For Users of the App

1. **Create your question file**: Follow the format specification exactly
2. **Use the sample**: Download the sample file first to understand the format
3. **Practice regularly**: Load your questions and take multiple quizzes
4. **Review mistakes**: Use the "Incorrect Only" filter to focus on problem areas
5. **Customize settings**: Adjust randomization and feedback to match your study style

---

## Conclusion

This implementation plan provides a complete roadmap for building a functional, polished trivia quiz app. The phased approach ensures each component works before adding complexity, making it ideal for AI-assisted development platforms.

The final product will be:
- ✅ Self-contained (single HTML file)
- ✅ Fully offline capable
- ✅ Mobile responsive
- ✅ Accessible (keyboard navigation, high contrast)
- ✅ Feature-rich (settings, progress tracking, detailed results)
- ✅ The Office themed

Good luck building your trivia quiz app! 🎉📄