# SWIPE Automatic Invoice Management Frontend
---

## Setup Frontend
1. **Change Backend URL to local backend URL:**
   * Go to `frontend/config.tsx` file and
     Update the following line to localhost backend URL
     ```
     export const backendURL = "https://swipe-invoice-management.vercel.app";
     ```
     to
     ```
      export const backendURL = "http://localhost:4000";
     ```
3. **Start App**
```
  cd frontend
  npm install
  npm run dev
```

4. **Open link in browser:**
`
http://localhost:3000
`

> Please visit the Frontend Documentation for a detailed overview of the code: [Frontend Docs wiki](https://github.com/hemanth-sunkireddy/Swipe-Invoice-Management/wiki/Frontend-Docs)


## Details about the frontend code
### Folder Structure
```
(base) hemanth@Sunkireddy frontend % tree
.
├── README.md
├── config.tsx
├── next-env.d.ts
├── next.config.mjs
├── package-lock.json
├── package.json
├── postcss.config.mjs
├── public
│   └── images
│       ├── center-image-home.webp
│       ├── home-page.png
│       ├── swipe-logo.svg
│       └── swipe_logo.png
├── src
│   ├── app
│   │   ├── customers
│   │   │   └── page.tsx
│   │   ├── file-upload
│   │   │   └── page.tsx
│   │   ├── globals.css
│   │   ├── invoice-detail
│   │   │   └── page.tsx
│   │   ├── invoices
│   │   │   └── page.tsx
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── products
│   │       └── page.tsx
│   ├── components
│   │   ├── Container.tsx
│   │   ├── Footer.tsx
│   │   ├── Header.tsx
│   │   └── Hero.tsx
│   ├── data
│   │   ├── footer.ts
│   │   ├── hero.ts
│   │   ├── menuItems.ts
│   │   └── siteDetails.ts
│   └── types.ts
├── tailwind.config.ts
└── tsconfig.json
```

### File Descriptions

* *config.tsx:* Contains configuration variables like backend URLs used for API requests.

* *public/images:* Stores static images used in the project.

* *src/app/page.tsx:* The main entry point of the app (homepage).

* *src/app/layout.tsx:* Defines the global layout, including headers and footers.

* *src/app/customers/page.tsx:* Displays List of customers. (Customer Tab)

* *src/app/file-upload/page.tsx:* Handles different file uploads and display response message from server.

* *src/app/invoices/page.tsx:* Lists all invoices. (Invoice Tab)

* *src/app/products/page.tsx:* Displays all Products. (Products Tab)

* *src/components/Footer.tsx:* Renders the footer section.

* *src/data/footer.ts:* Stores footer-related data.

* *src/components/Header.tsx:* Displays the site’s header and navigation bar.

* *src/types.ts:* Defines TypeScript types used across the app for invoices, customers and products.





> Template I used for this project: [Finwise Landing template](https://vercel.com/templates/next.js/finwise-saas-landing-page)