# PERSONAL PORTFOLIO WEBSITE

## Design System & Development Plan

**Project:** Personal Portfolio Website  
**Version:** 2.0  
**Design Direction:** Natural Earthtone  
**Design Style:** Clean, Organic, Warm & Professional  
**Layout:** Single Page Website  
**Technology:** React + Vite + CSS  
**Content:** Dummy Content  
**Status:** Design Approved – Ready for Development

---

# 1. PROJECT OVERVIEW

## 1.1 Project Objective

Membangun website personal portfolio yang aesthetic, modern, profesional, minimalis, dan mudah dibaca.

Website digunakan untuk memperkenalkan profil pribadi serta menampilkan kemampuan dan pengalaman profesional.

Tujuan utama:

- Membangun personal branding.
- Menampilkan hasil proyek.
- Memperlihatkan keterampilan teknis.
- Menampilkan riwayat pendidikan dan pengalaman.
- Menampilkan beberapa sertifikat.
- Mempermudah recruiter atau pengunjung menghubungi pemilik website.

## 1.2 Design Direction

Nama konsep: NATURAL EARTHTONE

Karakter visual:

- Natural dan hangat.
- Minimalis tetapi tidak kosong.
- Profesional tetapi tidak kaku.
- Aesthetic tanpa terlalu banyak dekorasi.
- Mengutamakan keterbacaan.
- Menggunakan foto profil dengan ukuran medium.
- Memanfaatkan whitespace untuk menciptakan tampilan yang rapi.

Hindari:

- Warna terlalu mencolok.
- Terlalu banyak card.
- Ornamen dekoratif berlebihan.
- Animasi berlebihan.
- Typography yang sulit dibaca.
- Foto profil yang terlalu besar.

## 1.3 Design Principles

1. Readability: konten mudah dipahami.
2. Simplicity: mengutamakan elemen yang diperlukan.
3. Consistency: semua komponen menggunakan sistem desain yang sama.
4. Visual Balance: proporsi teks, foto, dan ruang harus seimbang.
5. Responsiveness: nyaman digunakan pada semua ukuran layar.
6. Professionalism: tetap terlihat sebagai portofolio profesional bidang IT.

---

# 2. DESIGN SYSTEM

## 2.1 Color Palette

Menggunakan warna natural earthtone.

| Color       | Hex     | Usage                |
| ----------- | ------- | -------------------- |
| Linen       | #F3EEE5 | Main Background      |
| Soft Sand   | #DED3C2 | Secondary Background |
| Warm Taupe  | #B6A58D | Border & Accent      |
| Sage Olive  | #7B8063 | Secondary Accent     |
| Earth Brown | #8A654B | Primary Button       |
| Deep Earth  | #3E3932 | Heading              |
| Warm Gray   | #6D675E | Body Text            |
| Off White   | #FFFDF9 | Card Background      |

Color rules:

- Linen menjadi warna background utama.
- Off White digunakan untuk kartu dan area konten tertentu.
- Deep Earth digunakan untuk heading.
- Warm Gray digunakan untuk paragraf.
- Sage Olive digunakan sebagai aksen.
- Earth Brown digunakan untuk tombol utama.
- Soft Sand dan Warm Taupe digunakan sebagai warna pendukung.

Jangan menggunakan semua warna dengan intensitas yang sama. Utamakan background terang dan aksen secukupnya.

## 2.2 Typography

Primary Heading:

- Font: DM Serif Display
- Weight: 400
- Usage: Hero heading dan section heading tertentu.

Body:

- Font: DM Sans
- Weight: 400–500
- Usage: paragraf, navigasi, deskripsi proyek.

Button:

- Font: DM Sans
- Weight: 600

Typography scale:

| Element | Desktop |  Mobile |
| ------- | ------: | ------: |
| H1      | 48–54px | 34–38px |
| H2      | 32–36px | 26–30px |
| H3      | 21–24px | 19–21px |
| Body    | 15–16px | 14–16px |
| Caption | 13–14px | 12–13px |

Line height:

- Heading: 1.15–1.3.
- Body: 1.6–1.75.

## 2.3 Layout System

Maximum container width:

- 1120px.

Horizontal padding:

- Desktop: 48px.
- Tablet: 32px.
- Mobile: 20px.

Section spacing:

- Desktop: 88–104px.
- Tablet: 72px.
- Mobile: 56–64px.

Component spacing:

- Card gap: 20–24px.
- Paragraph spacing: 12–16px.
- Heading to content: 24–32px.

Border radius:

- Buttons: 8px.
- Cards: 12px.
- Images: 12–16px.

Shadow:

- Soft and subtle only.

## 2.4 Image Guidelines

Hero profile:

- Medium-sized portrait.
- Approximately 28–32% of hero content width on desktop.
- Maintain natural image proportions.
- Rounded corners.
- Avoid oversized circular portraits.

Project images:

- Use consistent image aspect ratios.
- Recommended 16:10.
- Prioritize actual project screenshots.

Certificate images:

- Recommended 4:3.
- Maintain original image proportions.
- Allow enlarged viewing.

Dummy images:

- Use temporary images for development.
- Replace with real images before publishing.

---

# 3. WEBSITE STRUCTURE

Single-page website with smooth scrolling navigation.

Section order:

1. Navbar
2. Hero
3. About Me
4. Skills
5. Projects
6. Education & Experience
7. Certificates
8. Contact
9. Footer

## 3.1 Navbar

Elements:

- Logo or personal initials.
- Home.
- About.
- Skills.
- Projects.
- Education.
- Certificates.
- Contact.

Behavior:

- Sticky navigation.
- Smooth scrolling.
- Active navigation state.
- Responsive mobile menu.

Visual:

- Transparent or linen background.
- Minimal typography.
- Thin bottom border when appropriate.

## 3.2 Hero Section

Layout:

- Two-column desktop composition.
- Text on the left.
- Medium-sized profile photo on the right.
- Single-column composition on mobile.

Dummy content:

Name:
Alex Morgan

Role:
Aspiring Data Analyst & IT Enthusiast

Introduction:
"Hello! I'm a Computer Science graduate with an interest in data, technology, and creating practical digital solutions."

Buttons:

- View My Projects
- Contact Me

Additional detail:

- Small availability or professional-interest label.
- Subtle decorative background shape only if needed.

## 3.3 About Me

Dummy content:

"I'm a Computer Science graduate interested in technology, data analysis, and digital problem-solving. I enjoy exploring new tools, learning continuously, and transforming information into practical solutions."

Include:

- Short personal introduction.
- Education background.
- Professional interests.
- Career interests.

Layout:

- Readable text column.
- Optional secondary portrait or simple decorative element.
- Avoid excessive card containers.

## 3.4 Skills

Categories:

Technical Skills:

- Microsoft Excel
- SQL
- Python
- HTML
- CSS
- JavaScript

Tools:

- Visual Studio Code
- GitHub
- Figma
- Microsoft Office

Display:

- Simple categorized lists or compact skill tags.
- Small outline icons where useful.
- No arbitrary skill percentage bars.
- Avoid claiming advanced proficiency for dummy skills.

## 3.5 Projects

Display three dummy project examples.

Project 1:
Sales Performance Dashboard

Category:
Data Analytics

Tools:
Excel

Description:
"A sales dashboard designed to monitor business performance, compare sales trends, and present key metrics."

Project 2:
Customer Data Analysis

Category:
Data Analytics

Tools:
SQL, Excel

Description:
"An exploratory data project focused on customer behavior and purchasing patterns."

Project 3:
Personal Portfolio Website

Category:
Frontend Development

Tools:
React, JavaScript, CSS

Description:
"A responsive personal portfolio website built with React and modern web development practices."

Project card elements:

- Project thumbnail.
- Project title.
- Category.
- Short description.
- Technology tags.
- View Details link.
- GitHub link placeholder.

Layout:

- Three-column grid on large desktop.
- Two-column grid on tablet.
- One-column grid on mobile.

## 3.6 Education & Experience

Education dummy data:

Bachelor of Computer Science  
Example University  
2020–2024

Experience dummy data:

Administrative Staff  
Example Company  
2024–Present

Additional dummy organization experience:

Student Organization Committee  
Example University  
2022–2023

Display:

- Vertical timeline or clean chronological list.
- Institution/company name.
- Position or degree.
- Period.
- Brief description.

## 3.7 Certificates

Display three dummy certificates:

1. Data Analytics Fundamentals
2. SQL for Beginners
3. Introduction to Python Programming

Each certificate includes:

- Certificate thumbnail.
- Certificate name.
- Issuing organization.
- Year.
- View Certificate action.

Layout:

- Three-column gallery on desktop.
- Two columns on tablet.
- One or two columns on mobile depending on available width.

Interaction:

- Certificate image can be enlarged.
- Use modal or lightbox.
- Provide close button and keyboard accessibility.

## 3.8 Contact

Dummy contact information:

Email:
hello@example.com

LinkedIn:
linkedin.com/in/example

GitHub:
github.com/example

Elements:

- Short invitation to connect.
- Email button.
- LinkedIn link.
- GitHub link.

Design:

- Warm earthtone background.
- Strong but simple heading.
- Minimal social icons.
- No unnecessary contact form in the initial version.

## 3.9 Footer

Elements:

- Name or initials.
- Copyright year.
- Social links.
- Back to top link.

---

# 4. TECHNOLOGY STACK

| Technology   | Purpose                       |
| ------------ | ----------------------------- |
| HTML         | Website structure             |
| CSS          | Styling and responsive layout |
| JavaScript   | Interactive behavior          |
| React        | UI components                 |
| Vite         | Development environment       |
| Lucide React | Icons                         |
| Git          | Version control               |
| GitHub       | Source code repository        |
| Vercel       | Deployment                    |

Additional:

- Google Fonts: DM Serif Display and DM Sans.
- Local image assets for portfolio images.
- No backend required for the initial version.

---

# 5. DEVELOPMENT ENVIRONMENT

Required software:

- Visual Studio Code.
- Node.js.
- npm.
- Git.
- Modern web browser.

Current environment:

- Node.js: v26.14.0
- npm: 11.21.3
- Git: 2.38.1.windows.1

Create project:

```bash
npm create vite@latest portfolio-website -- --template react
```

Enter folder:

```bash
cd portfolio-website
```

Install dependencies:

```bash
npm install
```

Install icon library:

```bash
npm install lucide-react
```

Run development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

---

# 6. PROJECT FOLDER STRUCTURE

```text
portfolio-website/
│
├── public/
│   └── images/
│       ├── profile-placeholder.jpg
│       ├── project-1.jpg
│       ├── project-2.jpg
│       ├── project-3.jpg
│       ├── certificate-1.jpg
│       ├── certificate-2.jpg
│       └── certificate-3.jpg
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Skills.jsx
│   │   ├── Projects.jsx
│   │   ├── Education.jsx
│   │   ├── Certificates.jsx
│   │   ├── Contact.jsx
│   │   └── Footer.jsx
│   │
│   ├── styles/
│   │   ├── variables.css
│   │   ├── global.css
│   │   ├── components.css
│   │   └── responsive.css
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── index.html
├── package.json
└── README.md
```

---

# 7. DEVELOPMENT ROADMAP

## Phase 1 — Environment Setup

Tasks:

- Create React project using Vite.
- Install dependencies.
- Prepare folder structure.
- Run the development server.
- Confirm the initial React page works.

Deliverable:
Working React application.

## Phase 2 — Design Foundation

Tasks:

- Define CSS color variables.
- Import typography.
- Create global styles.
- Configure container and spacing.
- Build reusable buttons.
- Build reusable project and certificate cards.

Deliverable:
Consistent design system in CSS.

## Phase 3 — Website Structure

Implementation order:

1. Navbar
2. Hero
3. About
4. Skills
5. Projects
6. Education & Experience
7. Certificates
8. Contact
9. Footer

All content initially uses dummy text and images.

Deliverable:
Complete single-page portfolio.

## Phase 4 — Visual Refinement

Tasks:

- Adjust layout proportions.
- Refine image sizes.
- Improve spacing and alignment.
- Add subtle transitions.
- Add appropriate icons.
- Verify color consistency.
- Check readability.

Deliverable:
Polished Natural Earthtone portfolio.

## Phase 5 — Responsive Development

Desktop:

- Full navigation.
- Two-column hero.
- Three-column project grid.
- Three-column certificate grid.

Tablet:

- Adjust navigation.
- Two-column card grids.
- Reduced section spacing.

Mobile:

- Hamburger navigation.
- Stacked hero.
- Medium-to-small profile image.
- One-column project layout.
- Optimized typography and spacing.

Deliverable:
Responsive portfolio website.

## Phase 6 — Testing

Tasks:

- Functional testing.
- Responsive testing.
- Visual testing.
- Accessibility checks.
- Production build.

Deliverable:
Ready-to-review portfolio website.

---

# 8. TESTING CHECKLIST

## Functional Testing

- [ ] Navbar links work.
- [ ] Smooth scrolling works.
- [ ] Mobile menu works.
- [ ] Project links work.
- [ ] Certificate lightbox works.
- [ ] Email link works.
- [ ] Social links work.
- [ ] Back to top works.

## Visual Testing

- [ ] Earthtone palette is consistent.
- [ ] Heading and paragraph hierarchy is clear.
- [ ] Profile image is medium-sized.
- [ ] Project cards are consistent.
- [ ] Certificate images are proportionate.
- [ ] No unnecessary decorations.
- [ ] Sufficient whitespace.
- [ ] Text is easy to read.

## Responsive Testing

Test at:

- 1440px desktop.
- 1024px laptop/tablet.
- 768px tablet.
- 375px mobile.
- 320px small mobile.

## Technical Testing

- [ ] No console errors.
- [ ] No broken image paths.
- [ ] No broken links.
- [ ] No horizontal overflow.
- [ ] All React components render.
- [ ] npm run build succeeds.

Build command:

```bash
npm run build
```

---

# 9. COMPLETION CRITERIA

The initial portfolio is ready for review when:

1. All agreed sections exist.
2. Dummy content is visible.
3. Natural Earthtone design is applied consistently.
4. Layout is responsive.
5. All navigation and interactions work.
6. No critical errors remain.
7. Production build succeeds.

After approval:

- Replace dummy profile with real profile.
- Replace dummy projects with actual work.
- Add actual education and experience.
- Upload genuine certificates.
- Update contact information.
- Publish through GitHub and Vercel.

---

**FINAL DESIGN DIRECTION**

Natural Earthtone  
Clean · Warm · Organic · Professional

**Development Status:** Design System Approved  
**Next Milestone:** React + Vite Project Setup
