# Student Attendance Check

Check your attendance live from MASC (Madha Arts and Science College).

**Version:** 1.9.7

## Live links

- **Teacher leave approval page:** https://student-attendance-server-9j9b.onrender.com/teacher/leaves
- **Leave server (API):** https://student-attendance-server-9j9b.onrender.com
- **Server code (GitHub):** https://github.com/sreejithsureshkumar7-sketch/Student-Attendance-Server

## What it is

An Android app for MASC students. Log in with your **Register Number** and **date of birth** and see your live attendance — no need to ask staff or wait for a list.

## Features

- Login with Register Number + date of birth, checked by Firebase Authentication (if the date of birth is not added in MASC yet, ask class staff to add it first)
- Stays logged in when the app is closed — only the Firebase session token is kept on the phone, never the date of birth; Log out clears it
- Student details + attendance % ring
- Subject-wise attendance %
- Date-wise attendance list
- Calendar view (green = Present day, red = Absent/leave day)
- Leave request — saved on the phone and in Firebase; status shows Pending / Accepted / Rejected
- Download report (PDF) — saves to the Downloads folder
- Tamil / English toggle
- Daily 8:00 AM reminder + low-attendance alert (local notifications only)

## How leave approval works

1. The student applies for leave in the app.
2. The leave is saved in Firebase (`leaveRequests`, status `pending`).
3. The teacher opens the [teacher leave approval page](https://student-attendance-server-9j9b.onrender.com/teacher/leaves) and accepts or rejects it.
4. The status shows back in the student's app.

## Install

Download the APK from the releases / files and install it on your phone (tap **More details → Install anyway** on the Play Protect prompt — the app is sideloaded, not from the Play Store).

## Tech

HTML / CSS / JavaScript (WebView app) · Firebase (MASC data) · Node.js server on Render

By **Sreejith S**, B.Sc Computer Science (2025–2028), Madha Arts and Science College, Chennai.
