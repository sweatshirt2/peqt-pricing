# PEQT – Pedagogy for Quality Tutoring

## Building the Platform That Will Professionalize Addis Ababa's Tutors

---

## What We're Building

PEQT is the first **100% online pedagogical certification platform** for private tutors in Addis Ababa — built in partnership with the Education Bureau.

Here's what it does in simple terms:

- **Tutors** take online courses, pass quizzes, and earn government-aligned certificates
- **Parents** search a verified directory to find qualified tutors in their area
- **The Education Bureau** gets real-time data to monitor quality and compliance
- **Everyone wins** — tutors earn more, parents get better tutors, students learn better

---

## What's Inside the Platform

### 1. Tutor Learning Portal
Tutors log in, take courses, watch videos, complete modules, and earn certificates. Works offline too — so even with spotty internet, they won't lose progress.

### 2. Public Tutor Directory
Parents search for certified tutors by sub-city (Bole, CMC, Ayat...), subject, and certification level. Every tutor has a profile with ratings, reviews, and verified credentials.

### 3. Admin & Bureau Dashboard
You and the Education Bureau see everything — how many tutors are trained, completion rates, tutor density by area, compliance alerts, and more.

### 4. Certificate System
When a tutor passes all modules and the final quiz, the system automatically generates a tamper-proof PDF certificate with a QR code that anyone can verify.

### 5. Payment System
Tutors pay for certification. Parents pay for directory access. Integrated with Telebirr, Chapa, or whatever payment method you prefer.

---

## Pricing Packages

I've put together three options depending on where you want to start.

---

### 🚀 MVP Package — 150,000 ETB

**Best for:** Getting started fast, testing the concept, launching the pilot

**What you get:**
- ✅ Level 1 (Foundation) courses only
- ✅ Basic tutor portal — login, watch videos, complete modules, take quizzes
- ✅ Simple tutor directory — search by name and sub-city
- ✅ Admin panel — manage users and courses
- ✅ Basic certificate generation (PDF)
- ✅ Deployed on Yegara VPS

**Timeline:** 10-14 weeks (about 3 months)

**What's NOT included:**
- ❌ Level 2 and Level 3 courses (can be added later)
- ❌ Offline PWA support
- ❌ Payment integration (manual payment tracking only)
- ❌ Bureau analytics dashboard
- ❌ Flutter mobile app

**Who this is for:** If you want to launch the pilot with 100 tutors, prove the concept works, and build from there — this is your starting point.

---

### ⭐ Standard Package — 420,000 ETB (Recommended)

**Best for:** The full platform as documented — everything you need to launch publicly

**What you get:**
- ✅ All 3 certification levels (Foundation, Specialization, Inclusive Education)
- ✅ Full tutor portal with offline PWA support (works without internet)
- ✅ Public directory with advanced search, filters, ratings, and reviews
- ✅ Admin dashboard — full user management, course builder, analytics
- ✅ Bureau insights dashboard — charts, tutor density maps, compliance tracking
- ✅ Payment integration (Telebirr, Chapa, or your preferred provider)
- ✅ Certificate system with QR code verification
- ✅ Email notifications for completions, certificates, and payments
- ✅ SEO-optimized directory (parents find you on Google)
- ✅ Deployed, tested, and ready for public launch

**Timeline:** 5-7 months

**Who this is for:** If you're serious about launching the full platform and don't want to build in pieces — this is the one. You get everything in one go, fully tested and production-ready.

---

### 📱 Full Package (with Flutter Mobile App) — 650,000 ETB

**Best for:** Going all-in — web platform + native mobile app

**What you get:**
- ✅ **Everything in the Standard Package**
- ✅ Flutter mobile app for Android (iOS-ready too if you want)
- ✅ Offline-first mobile experience — tutors download courses and study without internet
- ✅ Push notifications for new courses, quiz reminders, certificate alerts
- ✅ Mobile-optimized directory for parents on the go
- ✅ 6 months priority support after launch (instead of 3)

**Timeline:** 7-9 months

**Who this is for:** If you want tutors to have a professional mobile experience and you're thinking long-term — this gives you the complete ecosystem.

---

## How the Standard Package Will Be Built (Phase by Phase)

Here's exactly what happens when we work together:

### Phase 1: Foundation & Setup (Weeks 1-3)

**What I'm building:**
- System architecture and database design
- Setting up the backend (NestJS) and database (PostgreSQL)
- Deploying the development server on Yegara VPS
- Setting up the project structure for all three apps (tutor portal, directory, admin)

**What you'll see:**
- A working development URL you can visit
- The database structure for your review
- A clear project timeline with milestones

**What I need from you:**
- Final confirmation on user roles (tutor, parent, admin, bureau)
- Any specific branding guidelines (colors, logo, fonts)
- Access to your Yegara VPS or hosting account

---

### Phase 2: Authentication & Core Backend (Weeks 4-7)

**What I'm building:**
- User registration and login (email, phone, password)
- Role-based access (tutors see courses, parents see directory, admins see everything)
- Course and module management APIs
- Quiz engine APIs
- Progress tracking system

**What you'll see:**
- A working login/registration page
- API documentation you can test
- A demo of how user roles work

**What I need from you:**
- Feedback on the registration flow (what info do you need from tutors?)
- Confirmation on quiz logic (how many questions, passing score, retry policy)

---

### Phase 3: Tutor Portal – First Version (Weeks 6-10)

**What I'm building:**
- The main tutor dashboard
- Course listing and detail pages
- Module completion interface (mark modules as done)
- Progress tracking with visual bars
- Offline support (service workers cache content for spotty internet)

**What you'll see:**
- A fully clickable tutor portal where you can browse courses
- Progress tracking that actually works
- I'll share it with 2-3 pilot tutors for their feedback

**What I need from you:**
- Course content (videos, text, quiz questions) for at least Level 1
- Feedback from pilot tutors on usability

---

### Phase 4: Quiz Engine & Certificates (Weeks 9-12)

**What I'm building:**
- Quiz interface with timer and answer tracking
- Auto-grading system (instant pass/fail results)
- Certificate generation (beautiful PDF with QR code)
- QR verification page (anyone can scan and verify a certificate)
- Email notifications when tutors complete courses

**What you'll see:**
- A working quiz you can take
- A sample certificate with your branding
- The verification page in action

**What I need from you:**
- Certificate design approval (layout, text, Education Bureau logo placement)
- Confirmation on email templates (what should the emails say?)

---

### Phase 5: Public Tutor Directory (Weeks 11-14)

**What I'm building:**
- Next.js website optimized for Google search
- Tutor profile pages (photo, subjects, rating, certification level, location)
- Search and filter by sub-city, subject, and level
- Rating and review system for parents
- Parent account creation

**What you'll see:**
- A live directory website you can share with parents
- Search that actually finds the right tutors
- I'll test it with a parent focus group if you have one

**What I need from you:**
- Feedback on what parents should see on tutor profiles
- Any specific sub-cities or areas you want to prioritize

---

### Phase 6: Admin & Bureau Dashboards (Weeks 13-16)

**What I'm building:**
- Admin panel — manage tutors, parents, courses, certificates
- Bureau analytics dashboard — total trained, completion rates, certifications issued
- Tutor density map by sub-city (visual bars or map)
- Compliance and activity logs
- Export to CSV/PDF for reports

**What you'll see:**
- A working admin panel where you can manage everything
- Bureau dashboard with real charts and data
- I'll demo it to the Education Bureau if needed

**What I need from you:**
- Bureau dashboard requirements (what metrics do they care about?)
- Any specific reports they need

---

### Phase 7: Payment Integration (Weeks 15-17)

**What I'm building:**
- Telebirr / Chapa / ArifPay integration (whichever you prefer)
- Payment webhook handling (automatic confirmation when payment goes through)
- Invoice and receipt generation
- Subscription logic for parent directory access
- Failed payment retry flow

**What you'll see:**
- A working payment flow you can test with real money
- Receipts and invoices generated automatically
- Transaction history in the admin panel

**What I need from you:**
- Your payment provider account setup (I'll guide you through it)
- Pricing confirmation (how much do tutors pay? how much do parents pay?)

---

### Phase 8: Testing, Polish & Launch (Weeks 17-20)

**What I'm building:**
- End-to-end testing (every feature, every user role)
- Mobile and cross-browser testing
- Performance optimization (fast loading, even on slow internet)
- Security audit (protecting user data, preventing cheating)
- Bug fixes from all previous phases
- Production deployment
- Documentation and training for your team

**What you'll see:**
- A fully tested, production-ready platform
- A training session on how to use the admin panel
- Complete documentation for future developers

**What I need from you:**
- Final user acceptance testing (you click through everything and confirm it works)
- Launch approval

---

## Payment Schedule

I don't ask for everything upfront. You pay as you see progress.

| When | Amount | What You're Paying For |
|------|--------|----------------------|
| **Before we start** | Negotiable (typically 15-25%) | This gets us started — we can discuss what works for your budget |
| **Phase 2 complete** | 15% | Backend APIs are working, you can test login and course management |
| **Phase 4 complete** | 15% | Quiz and certificates are working — you'll see a real certificate with your branding |
| **Phase 6 complete** | 15% | Admin and Bureau dashboards are live — you can see real data and charts |
| **Phase 7 complete** | 15% | Payments are integrated — you can accept real transactions |
| **Launch day** | Remaining balance | Everything is tested, deployed, and ready for the public |

**For the Standard Package (420,000 ETB), here's an example of how it could look:**

| When | Payment | Cumulative |
|------|---------|------------|
| Before we start | 63,000 ETB (15%) | 63,000 ETB |
| Phase 2 complete | 63,000 ETB | 126,000 ETB |
| Phase 4 complete | 63,000 ETB | 189,000 ETB |
| Phase 6 complete | 63,000 ETB | 252,000 ETB |
| Phase 7 complete | 63,000 ETB | 315,000 ETB |
| Launch day | 105,000 ETB (25%) | **420,000 ETB** |

But honestly — if you're more comfortable starting with a smaller deposit and paying more later, we can work that out. I'm flexible on the initial payment. What matters is that we both feel good about the arrangement.

---

## What Happens After Launch

I'm not going to disappear after handover. Here's what's included:

### 3 Months Free Support (Standard Package)
- Bug fixes at no extra cost
- Server monitoring and backups
- Minor tweaks (text changes, small UI adjustments)
- Email/Telegram support within 24 hours

### Optional: Ongoing Maintenance — 10,000-15,000 ETB/month
After the free period, if you want continued support:
- Priority bug fixes
- Monthly security updates
- Performance monitoring
- Small feature additions (up to 5 hours/month)

---

## What's NOT Included (But Can Be Added)

These are things that come up sometimes but aren't part of the core platform:

| Feature | Additional Cost | Timeline |
|---------|----------------|----------|
| Flutter mobile app | +230,000 ETB (or upgrade to Full Package) | +2-3 months |
| Amharic language support (full translation) | +20,000 - 40,000 ETB | +2-3 weeks |
| Advanced video hosting (private, not YouTube) | +30,000 - 60,000 ETB | +2-3 weeks |
| AI tutor matching algorithm | +40,000 - 80,000 ETB | +3-4 weeks |
| Integration with school systems | +30,000 - 60,000 ETB | +2-4 weeks |

If any of these come up later, we'll discuss the cost and timeline before I start. No surprises.

---

## Why Work With Me

I'll be honest — you could find someone cheaper. There are junior developers who'll quote you 100,000 ETB. And you could hire an agency that'll charge you 800,000+ ETB.

Here's why this is the sweet spot:

**1. I've done this before.** I know the tech stack, I know the pitfalls, and I know how to deliver a platform like this without wasting your time or money.

**2. You're not paying for overhead.** Agencies have offices, managers, and meetings. I have a laptop and a track record. You're paying for the work, not the bureaucracy.

**3. I'll tell you when something is a bad idea.** If you ask for a feature that'll cost more than it's worth, I'll say so. I'm here to build something that works for your business, not just check boxes.

**4. You'll see progress every 2-3 weeks.** No disappearing for months and coming back with something you didn't ask for. You'll have a working URL to click through at every phase.

**5. I care about this project.** A platform that improves education quality in Addis Ababa? That's something I want to be part of. I'll treat it like my own.

---

## What I Need From You to Get Started

1. **A clear decision.** Tell me which package you want, and we'll sign a simple agreement.
2. **Initial payment.** We'll agree on an amount that works for both of us — I'm flexible here.
3. **Course content.** Videos, text, quiz questions — whatever you have for Level 1.
4. **A point of contact.** One person on your side who can answer questions and approve things within 2-3 days.
5. **Hosting access.** Yegara VPS account or I can help you set it up.

That's it. I handle the rest.

---

## Let's Talk

If you've read this far, you're serious about this project. So am I.

Here's what happens next:

1. We have a call or meeting to go through this document together
2. You tell me which package makes sense for your timeline and budget
3. We agree on a start date and initial payment amount that works for you
4. I send a simple contract and invoice
5. You make the deposit
6. I start building

**No pressure. No rush.** Take your time, review this with your team, and let me know when you're ready.

---

*Built with care for Addis Ababa's tutors, parents, and students.*

*Last updated: April 2026*
