# Motabe3 – Phase 3: Quran, Islamic Worship & Daily Tasks Management

Update the existing Motabe3 application and integrate four major independent modules.

IMPORTANT:
Do not remove, replace, or damage any existing features, including YouTube series, listening schedules, alarms, and progress tracking.

The goal is to transform Motabe3 into a comprehensive personal assistant for religious commitment, daily habits, and everyday productivity.

Maintain the existing Arabic RTL design, database architecture, and application identity.

# MODULE 1: القرآن الكريم – Complete Holy Quran

Create a dedicated section called:

"القرآن الكريم"

This section must contain the ENTIRE Holy Quran, from Surat Al-Fatiha to Surat An-Nas.

## A. Complete Quran Reader

Include:
- All 114 Surahs.
- All 30 Juz.
- All 60 Hizbs.
- All Quranic verses.
- Arabic Quran text in a readable Uthmani script.
- Surah names and verse numbers.
- Navigation between Surahs and Juz.
- Search for Surahs and verses.
- Bookmarks.
- Last reading position.
- Adjustable text size.
- Dark reading mode.
- Full-screen Mushaf reading experience.

Use a verified, trusted Quranic text source. Never generate Quranic verses using AI or manually approximate the Quranic text.

Preserve the exact Quranic text and verify its integrity.

## B. Quran Audio

Integrate Quran recitation audio.

Features:
- Select from available reciters.
- Play an entire Surah.
- Play individual verses.
- Pause and resume.
- Repeat a verse or range of verses.
- Playback speed controls where supported.
- Continue listening in the background.
- Remember the last listening position.
- Download audio for offline listening when licensing and technical permissions allow.

Synchronize the highlighted verse with audio playback when possible.

## C. Daily Quran Wird – نظام الورد اليومي

This is one of the most important features.

Allow each user to create their own Quran reading commitment.

The user can choose their daily target using different methods:

1. Number of pages.
2. Number of verses.
3. Number of Surahs.
4. Number of Juz or Hizb.
5. Reading duration in minutes.

Examples:

- 2 pages every day.
- 5 pages every day.
- Half a Juz every day.
- One Juz every day.
- 15 minutes of Quran reading every day.

Let the user select a starting point and track progress from that point.

## D. Quran Wird Reminders

Allow multiple independent daily reminders.

For example:
- Morning Quran Wird at 7:00 AM.
- Afternoon Quran Wird at 4:00 PM.
- Night Quran Wird at 10:00 PM.

Each reminder must have:
- Its own time.
- Its own daily target.
- Its own enabled/disabled setting.
- Custom alarm sound.
- Snooze options.

When the reminder rings, show:

"حان موعد وردك من القرآن الكريم"

Actions:
- "ابدأ الورد"
- "تأجيل 10 دقائق"
- "تأجيل 30 دقيقة"
- "إكمال لاحقاً"

When the user starts reading, open the Quran directly at the relevant location.

## E. Quran Progress Tracking

Display:
- Today's completed pages.
- Daily target.
- Remaining pages.
- Weekly progress.
- Monthly progress.
- Total Quran reading progress.
- Current reading position.
- Completed Juz.
- Daily and weekly consistency streaks.

Add a dedicated page called:

"رحلتي مع القرآن"

Display a visual progress indicator for the entire Quran.

Allow users to adjust their daily target at any time without losing previous progress.

# MODULE 2: أذكار الصباح والمساء

Create a separate section called:

"الأذكار"

Inside it, create two completely independent sections:

1. أذكار الصباح.
2. أذكار المساء.

Do not combine the two sections.

## A. Morning Adhkar

Include the complete authentic morning adhkar.

For each dhikr show:
- Arabic text.
- Required repetition count.
- Source and reference when available.
- A simple repetition counter.

Allow the user to tap a counter to increase the number of repetitions.

Example:

"سبحان الله وبحمده"

Progress: 5 / 100

When the required repetitions are completed, visually mark the dhikr as completed.

Allow the user to navigate between adhkar easily.

## B. Evening Adhkar

Apply the same structure independently for evening adhkar.

Track morning and evening completion separately.

## C. Adhkar Reminders

Allow the user to customize:

- Morning reminder time.
- Evening reminder time.
- Reminder sound.
- Snooze duration.
- Reminder repetition.
- Days of the week.

Show dedicated reminders:

"حان وقت أذكار الصباح"

"حان وقت أذكار المساء"

When opening the reminder, take the user directly to the correct adhkar section.

## D. Adhkar Progress

Display:
- Morning adhkar completion percentage.
- Evening adhkar completion percentage.
- Daily completion history.
- Weekly consistency.
- Current streak.

Use reliable, verified sources for the adhkar content. Do not fabricate religious texts, repetition counts, or references.

Make the experience peaceful, distraction-free, and easy to use.

# MODULE 3: قيام الليل – Night Prayer Commitment

Create a completely independent and prominent section called:

"قيام الليل"

This feature should help the user establish a consistent habit of waking up for Qiyam Al-Layl.

It must have its own dedicated scheduling and alarm system.

## A. Custom Night Prayer Schedule

Allow the user to determine:

- Preferred waking time.
- Selected days of the week.
- Whether the reminder repeats weekly.
- Preferred alarm sound.
- Snooze duration.
- Optional preparation reminder before the alarm.

Example:

Saturday: 3:30 AM
Sunday: 3:30 AM
Monday: 3:30 AM
Tuesday: Off
Wednesday: 3:30 AM
Thursday: 3:30 AM
Friday: 3:30 AM

The user must have complete control over the schedule.

## B. Strong Night Prayer Alarm

This feature is a priority.

I do NOT want this to be a normal notification that the user can easily ignore.

Implement the strongest permitted native alarm experience on Android and iOS.

Requirements:

- A noticeable alarm sound.
- Alarm screen with a dark, peaceful night theme.
- Clear display of the user's chosen prayer time.
- Full-screen alarm presentation where supported.
- Persistent reminder until the user interacts with it.
- Snooze functionality.
- Reliable local scheduling.
- Proper permission handling.
- Reboot recovery where supported.

Display a motivational message:

"قم إلى الصلاة، فقد حان موعد قيام الليل."

Below it show:

"اجعل لك نصيباً من مناجاة الله في جوف الليل."

## C. Commitment-Based Alarm Interaction

I want the alarm experience to encourage the user to physically get up and pray.

Create these actions:

1. "قمت أصلي"
2. "تأجيل 5 دقائق"
3. "تأجيل 10 دقائق"
4. "تخطي اليوم"

When the user presses "قمت أصلي":

- Stop the alarm sound.
- Record that the user has started their night prayer session.
- Record the session date and time.
- Display a peaceful prayer session screen.

After the user's selected prayer duration, ask:

"هل أتممت قيام الليل؟"

Actions:
- "نعم، الحمد لله."
- "لم أتمكن اليوم."

IMPORTANT:
The application must be honest about its technical limitations.

It cannot independently verify that someone actually got out of bed or prayed.

Use an explicit user confirmation system instead of pretending to detect prayer.

Do not attempt to override operating system restrictions or prevent users from controlling their own devices.

## D. Night Prayer Progress

Create a dedicated progress page showing:

- Number of completed sessions.
- Weekly night prayer consistency.
- Monthly history.
- Current streak.
- Total recorded prayer duration.
- Days the user successfully woke up.

Show encouraging messages without shaming the user when they miss a session.

# MODULE 4: المهام اليومية – Smart To-Do List

Create a completely separate main navigation section called:

"مهامي"

This should work like a professional task management application.

The user must be able to create, organize, schedule, and receive reminders for everyday tasks.

## A. Add New Task

Create a prominent button:

"+ إضافة مهمة جديدة"

When adding a task, include:

- Task title.
- Detailed description.
- Date.
- Exact time.
- Optional end time.
- Priority.
- Category.
- Reminder settings.
- Repeat options.
- Optional notes.

Allow the user to save a task without setting a reminder.

## B. Task Categories

Create default categories:

- دراسة.
- جامعة.
- شغل.
- عبادة.
- صحة ورياضة.
- مهام شخصية.
- أخرى.

Allow users to create their own categories.

## C. Task Scheduling

Each task must have its own independent date and time.

Example:

Task 1:
Study Fixed Prosthodontics.
Date: December 15.
Time: 10:00 AM.

Task 2:
Gym.
Date: December 15.
Time: 7:00 PM.

Task 3:
Contact the dental lab.
Date: December 16.
Time: 12:00 PM.

Do not confuse task reminders with YouTube series reminders or religious reminders.

Each module must have its own schedule management.

## D. Task Notifications and Alarms

When a task's scheduled time arrives:

Show a clear reminder:

"عندك مهمة جديدة!"

Display the task title and its details.

Provide the following actions:

- "تم الإنجاز"
- "تأجيل 10 دقائق"
- "تأجيل 30 دقيقة"
- "تعديل الموعد"
- "إلغاء المهمة"

Allow the user to decide whether a task should use:
- Standard notification.
- Noticeable custom alarm.

The user must be able to customize the reminder for every individual task.

Support multiple reminders for the same task when needed, such as:
- One day before.
- One hour before.
- At the scheduled time.

## E. To-Do List Views

Build the following views:

1. Today – مهام اليوم.
2. Upcoming – المهام القادمة.
3. Calendar – التقويم.
4. Completed – المهام المكتملة.
5. Overdue – المهام المتأخرة.
6. All Tasks – كل المهام.

Allow the user to:
- Mark a task as completed.
- Edit a task.
- Delete a task.
- Reschedule a task.
- Duplicate a task.
- Add subtasks.
- Add notes.
- Sort tasks by priority or time.
- Search for tasks.

## F. Recurring Tasks

Allow users to create recurring tasks:

- Every day.
- Every week.
- Selected days.
- Every month.
- Custom recurrence.

When a recurring task is completed, automatically generate its next occurrence according to the recurrence rule.

Do not delete historical completion records.

## G. Task Progress Dashboard

Display:
- Tasks completed today.
- Remaining tasks.
- Overdue tasks.
- Weekly completion percentage.
- Monthly productivity.
- Task completion history.

Use a clear calendar and timeline.

# MODULE 5: Unified Daily Planner

Add an additional feature connecting all application modules.

Create a main dashboard called:

"يومي"

This should bring together:

- YouTube listening sessions.
- Quran reading sessions.
- Morning adhkar.
- Evening adhkar.
- Night prayer.
- Daily tasks.

Display everything in chronological order.

Example:

07:00 AM – أذكار الصباح.
07:30 AM – ورد القرآن.
09:00 AM – سلسلة أنوار السنة.
12:00 PM – مهمة الدراسة.
05:00 PM – الاستماع للسيرة النبوية.
08:00 PM – أذكار المساء.
10:00 PM – مهمة شخصية.
03:30 AM – قيام الليل.

Allow users to edit the times independently.

If multiple reminders overlap:
- Detect the conflict.
- Show a warning.
- Suggest an alternative time.
- Never automatically change a user's schedule without permission.

Create a unified daily completion indicator.

For example:

"أنجزت 7 من 10 التزامات اليوم."

Show a chronological timeline with completed, upcoming, and missed items.

# MODULE 6: Global Reminder Center

Create a separate reminder management page.

Name:
"مركز التنبيهات"

The user should be able to see all upcoming reminders in one place, including:

- Series reminders.
- Quran reminders.
- Morning adhkar.
- Evening adhkar.
- Night prayer.
- Daily tasks.

However, all reminders must remain independently configurable.

Include:
- Upcoming reminders.
- Active alarms.
- Missed reminders.
- Paused reminders.
- Completed sessions.

Allow filtering by module.

# MODULE 7: Database and Technical Architecture

Update the existing database to support the new modules.

Create separate database entities for:

Quran:
- Surah.
- Verse.
- Juz.
- Hizb.
- User reading position.
- Bookmarks.
- Daily reading targets.
- Reading history.

Adhkar:
- Dhikr ID.
- Arabic text.
- Repetition count.
- Source reference.
- User completion records.
- Morning/evening category.

Night Prayer:
- Schedule ID.
- User ID.
- Preferred time.
- Selected weekdays.
- Alarm preferences.
- Session start records.
- Completion confirmation.
- Prayer history.

Tasks:
- Task ID.
- User ID.
- Title.
- Description.
- Date.
- Time.
- Priority.
- Category.
- Reminder configuration.
- Recurrence rule.
- Completion status.
- Subtasks.
- Notes.

Keep the data separated logically while integrating all modules into the same user account.

Ensure proper data persistence and backup.

All schedules must use the user's local time zone.

## CRITICAL DEVELOPMENT REQUIREMENTS

1. Preserve every previously built feature.
2. Build actual functioning screens, not static mockups.
3. Implement real database operations.
4. Implement reliable notification scheduling.
5. Use native alarm integrations where supported.
6. Request all necessary permissions transparently.
7. Support Arabic RTL throughout.
8. Test independent reminders.
9. Test recurring tasks.
10. Test missed and completed sessions.
11. Test data persistence after restarting the application.
12. Test both Android and iOS.

Deliver a functioning application with all these new modules integrated.

The final experience should make Motabe3 a personal companion for:
- Quran.
- Dhikr.
- Night prayer.
- Educational listening.
- Daily productivity.

The user should be able to organize their spiritual life and everyday responsibilities in one place.
