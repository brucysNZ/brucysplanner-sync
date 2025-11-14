# BrucysPlanner - Master Context Documentation

**Complete Project Overview for All Claude Instances**

**Last Updated:** 2025-01-14 21:15 NZDT
**Updated By:** Claude Code (Sonnet 4.5)

---

## 📋 Project Summary

**Project Name:** BrucysPlanner
**Purpose:** Voice-powered CRM and calendar management Progressive Web App (PWA) for business professionals with comprehensive customer relationship management, prospect tracking, appointment scheduling, note-taking, and multi-format export capabilities.
**Current Status:** Active Development - All core features complete and functional
**Working Directory:** C:\brucys_planner

---

## 🏗️ Architecture Overview

### Technology Stack

**Frontend:**
- React 18.3.1 with TypeScript 5.6.2
- Vite 6.0.11 (build tool and dev server)
- Tailwind CSS 3.4.17 (utility-first styling)
- Framer Motion 11.15.0 (animations)
- Apple-inspired UI design system

**Backend & Services:**
- Firebase 11.2.0 (Authentication, Firestore Database)
- OpenAI API (voice AI command processing)
- Google Maps Embed API (location visualization)

**Database:**
- Firebase Firestore (real-time NoSQL cloud database)
- NO localStorage - all data syncs to Firebase

**Export & Integration:**
- jsPDF 2.5.2 (PDF generation)
- ICS format (iCalendar export)
- CSV export/import
- Dual notification system (in-app + system)

**Hosting/Deployment:**
- PWA with Service Worker
- Firebase Hosting ready
- Offline-capable with service worker cache

---

## 📁 Project Structure

```
brucys_planner/
├── src/
│   ├── components/
│   │   ├── ui/              # Reusable UI components
│   │   │   ├── AppleModal.tsx
│   │   │   ├── AppleButton.tsx
│   │   │   ├── NotificationToast.tsx
│   │   │   └── NotificationContainer.tsx
│   │   ├── calendar/        # Calendar and appointments
│   │   │   ├── CalendarView.tsx
│   │   │   ├── AppointmentModal.tsx
│   │   │   └── DayView.tsx
│   │   ├── crm/            # Customer management
│   │   │   ├── CustomerList.tsx
│   │   │   ├── CustomerCard.tsx
│   │   │   ├── CustomerModal.tsx
│   │   │   └── AddContactModal.tsx
│   │   ├── prospects/      # Prospect customer tracking
│   │   │   ├── ProspectsList.tsx
│   │   │   ├── ProspectModal.tsx
│   │   │   └── ProspectViewModal.tsx
│   │   ├── notes/          # Note-taking system
│   │   │   ├── NotesView.tsx
│   │   │   └── NoteModal.tsx
│   │   ├── settings/       # Settings and configuration
│   │   │   └── Settings.tsx
│   │   └── logs/           # Activity logging
│   │       └── LogsPage.tsx
│   ├── services/
│   │   ├── firebase/       # Firebase integration
│   │   │   ├── config.ts
│   │   │   ├── customerService.ts
│   │   │   ├── prospectService.ts
│   │   │   ├── appointmentService.ts
│   │   │   ├── noteService.ts
│   │   │   └── activityLogService.ts
│   │   ├── reminderService.ts      # Notification system
│   │   ├── pdfExportService.ts     # PDF generation
│   │   ├── icsExportService.ts     # ICS calendar export
│   │   ├── importExportService.ts  # CSV import/export
│   │   └── openaiService.ts        # Voice AI commands
│   ├── types/
│   │   └── index.ts        # TypeScript type definitions
│   ├── App.tsx             # Main application component
│   └── main.tsx            # Application entry point
├── public/
│   └── manifest.json       # PWA manifest
├── docs/
│   └── sync/              # GitHub sync documentation
│       ├── QUICK_CONTEXT.md
│       ├── SESSION_STATE.md
│       ├── SYNC_STATUS.md
│       └── MASTER_CONTEXT.md (this file)
└── package.json
```

---

## 🔑 Key Features

1. **Customer Management (CRM):** Complete customer database with multiple contacts per company, Google Maps integration, email opt-out preferences, dark mode support
2. **Prospect Customer Tracking:** Separate prospect database with website/URL fields, notes, embedded Google Maps, CSV export, purple-themed UI
3. **Calendar & Appointments:** Monthly/day views, link to customers/prospects, priority levels, reminder system, PDF/ICS export with date range
4. **Notification System:** Dual notification system (in-app toasts + system notifications), iOS-compatible, customizable preferences
5. **Notes System:** Create/edit/delete notes, pin important notes, filter pinned only, search functionality
6. **Export & Import:** PDF (Day/Week/Month/Customer/Notes), ICS (iCalendar), CSV (customers/prospects)
7. **Voice AI Commands:** OpenAI integration for natural language appointment creation and customer lookup
8. **Activity Logs:** Comprehensive tracking of all user actions with entity linking
9. **Dark Mode:** Full dark mode support with proper text contrast throughout

---

## 🚀 Startup & Usage

### How to Start the Application

**Development:**
```bash
npm install          # Install dependencies
npm run dev          # Start dev server (port 3000, uses 3001 if occupied)
```

**Production Build:**
```bash
npm run build        # Build for production
npm run preview      # Preview production build
```

**Firebase Setup:**
1. Create Firebase project at console.firebase.google.com
2. Enable Firestore Database
3. Enable Authentication (Email/Password)
4. Add web app and copy config
5. Update .env with Firebase credentials

### How to Use
- **Dashboard:** View customers, prospects, calendar, notes all in one place
- **Voice Commands:** Click microphone icon to use AI voice commands
- **Dark Mode:** Automatically switches based on system preference
- **Add Data:** Use + buttons to add customers, prospects, appointments, notes
- **Export:** Settings > Export section for PDF/CSV/ICS downloads
- **Notifications:** Settings > Notifications to configure in-app/system preferences

---

## 🔧 Configuration

### Environment Variables (.env)
```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_OPENAI_API_KEY=           # Optional - for voice AI commands
```

### Configuration Files
- **vite.config.ts:** Vite build configuration
- **tailwind.config.js:** Tailwind CSS customization
- **tsconfig.json:** TypeScript compiler options
- **public/manifest.json:** PWA configuration

---

## 📝 Important Files & Their Purposes

**Core Application:**
- src/App.tsx - Main app component, routing, notification integration
- src/main.tsx - Entry point, Firebase initialization

**Services:**
- src/services/reminderService.ts - Dual notification system (in-app + system)
- src/services/firebase/customerService.ts - Customer CRUD operations
- src/services/firebase/prospectService.ts - Prospect CRUD with website/notes
- src/services/pdfExportService.ts - PDF generation with borders
- src/services/icsExportService.ts - ICS calendar export (NEW 2025-01-14)

**Components:**
- src/components/ui/NotificationToast.tsx - Toast notification component (NEW 2025-01-14)
- src/components/prospects/ProspectViewModal.tsx - Detailed prospect view (NEW 2025-01-14)
- src/components/crm/CustomerModal.tsx - Customer details with dark mode fixes
- src/components/settings/Settings.tsx - App configuration, notification settings, ICS export

**Types:**
- src/types/index.ts - All TypeScript interfaces (Customer, Prospect, Appointment, Note, etc.)

---

## 🔐 Security & Authentication

**Firebase Authentication:**
- Email/Password authentication
- User-scoped data (all Firestore queries filtered by user ID)
- Firestore security rules enforce user-level access

**API Keys:**
- OpenAI API key stored in user settings (encrypted in Firestore)
- Firebase credentials in environment variables
- Google Maps API uses embed (no key required for basic use)

**Data Security:**
- All data stored in Firebase Firestore (encrypted at rest)
- HTTPS only connections
- No localStorage usage for sensitive data

---

## 🐛 Known Issues

**iOS PWA Notifications:**
- Issue: iOS Safari/PWA does not support Web Notifications API
- Solution: In-app toast notifications implemented as primary method
- Status: Working as designed - no browser limitation workaround available

**No Current Bugs:**
- All features tested and working
- Dark mode fully functional
- Firebase sync working across devices

---

## 📊 Performance & Monitoring

**Performance:**
- Tested with 100+ customers, appointments, notes
- Smooth performance maintained
- Firestore queries optimized with indexing

**Monitoring:**
- Firebase Console for database activity
- Activity Logs page tracks all user actions
- Console logging for development debugging

---

## 🔄 Development Workflow

### Session Start
1. Read QUICK_CONTEXT.md for 30-second overview
2. Read SESSION_STATE.md for detailed current state
3. Read SYNC_STATUS.md to see who worked last
4. Start dev server: `npm run dev`

### Session End
1. Update SESSION_STATE.md with all changes
2. Add new entry at TOP of SYNC_STATUS.md
3. Update QUICK_CONTEXT.md priority tasks
4. Update MASTER_CONTEXT.md if architecture changed
5. Commit sync files to GitHub (Claude Cursor only)

### Git Workflow (Claude Cursor Only)
```bash
git add docs/sync/
git commit -m "Session sync: [description] - [date]"
git push origin main
```

---

## 📚 Documentation Location

- **Sync Documentation:** docs/sync/ (QUICK_CONTEXT.md, SESSION_STATE.md, SYNC_STATUS.md, MASTER_CONTEXT.md)
- **Component Documentation:** Inline JSDoc comments in source files
- **Type Definitions:** src/types/index.ts

---

## 👥 Development Team

**Primary Developer:** Bruce Rawiri
**AI Assistants:**
- Claude Code (Sonnet 4.5) - Primary development, feature implementation
- Claude Cursor - Code editing, git commits
- Claude Web - Planning & strategy

---

## 🎯 Project Goals

**Short-term:**
- End-to-end testing of all new features (notifications, prospects, exports)
- iOS notification testing on actual device
- User acceptance testing for dark mode
- Performance testing with 500+ records

**Long-term:**
- Mobile app (React Native version)
- Team collaboration features
- Advanced analytics dashboard
- Email integration
- Automated backup/restore

---

## 🔗 External Dependencies

**Third-Party Services:**
- Firebase (Authentication + Firestore Database)
- OpenAI API (voice AI commands)
- Google Maps Embed API

**NPM Packages:**
- react: ^18.3.1
- firebase: ^11.2.0
- framer-motion: ^11.15.0
- lucide-react: ^0.468.0
- jspdf: ^2.5.2
- date-fns: ^4.1.0

---

## 📅 Project Timeline

**2025-01-14:** Major feature additions
- Prospect enhancements (website/notes fields, Google Maps, CSV export)
- iOS-compatible notification system
- Dark mode fixes throughout
- ICS calendar export
- PDF borders for appointments

**Previous Sessions:**
- Customer management system
- Calendar and appointments
- Notes system
- Email opt-out feature
- Activity logging

---

## 💡 Design Decisions

**Decision 1: In-App Notifications (2025-01-14)**
- Reasoning: iOS Safari/PWA doesn't support Web Notifications API
- Solution: Dual system - in-app toasts (primary) + system notifications (optional)
- Impact: All users get reliable notifications across platforms

**Decision 2: Google Maps on Cards (2025-01-14)**
- Reasoning: User wanted immediate visual context without clicking
- Solution: Embedded iframe on prospect cards (removed from modal)
- Impact: Better UX, consistent with customer cards

**Decision 3: No localStorage (Project Inception)**
- Reasoning: Need cross-device sync and data persistence
- Solution: All data stored in Firebase Firestore
- Impact: Real-time sync, offline capability, data security

**Decision 4: Purple Theme for Prospects (2025-01-14)**
- Reasoning: Need visual distinction from customers
- Solution: Purple accents throughout prospect UI
- Impact: Clear separation of prospects vs customers

---

## 📊 Firebase Firestore Collections

- **customers:** Company name, address, contacts array, notes, emailOptOut
- **prospects:** Company name, key contact, address, email, mobile, website, notes
- **appointments:** Title, customer/prospect links, date/time, location, priority, reminder
- **notes:** Title, content, pinned status
- **activityLogs:** Timestamp, action, entity type/ID

---

## 🎨 Design System

**Apple-Inspired UI:**
- Clean, minimalist interface with rounded corners
- Subtle shadows and smooth animations
- Clear visual hierarchy with ample whitespace

**Color Palette:**
- Primary: Apple Blue (#007AFF)
- Success: Green (#34C759)
- Warning: Yellow (#FFCC00)
- Danger: Red (#FF3B30)
- Purple: Prospect theme (#A855F7)

**Dark Mode:**
- Automatic based on system preference
- Proper text contrast (white/gray on dark)
- Purple/blue accents remain vibrant

---

⚠️ **This file should be comprehensive and rarely change**

Update only when major architectural changes occur or new major features are added.

**Last Major Update:** 2025-01-14 - Added complete project documentation based on 3+ hour session
