# FixaCar - Next.js Migration

This project has been migrated from React + Vite to Next.js with the app directory structure, featuring full internationalization support and SEO optimization.

## 🚀 Features

- **Next.js 14** with App Router
- **Full Internationalization** with next-i18next
- **Tailwind CSS** styling preserved
- **SEO Optimized** with meta tags and server-side rendering
- **Supabase Integration** ready
- **Responsive Design** maintained

## 📁 Project Structure

```
fixacar-nextjs/
├── app/
│   ├── components/          # All React components
│   ├── vehicle-selection/   # Vehicle selection page
│   ├── insurance-selection/ # Insurance selection page
│   ├── additional-options/  # Additional options page
│   ├── payment/            # Payment page
│   ├── globals.css         # Global styles
│   ├── layout.jsx          # Root layout
│   └── page.jsx            # Home page
├── public/
│   └── locales/            # Translation files
│       ├── en/             # English translations
│       └── fr/             # French translations
├── next.config.js          # Next.js configuration
├── next-i18next.config.js  # i18n configuration
├── tailwind.config.js      # Tailwind configuration
└── package.json            # Dependencies
```

## 🛠️ Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run development server:**
   ```bash
   npm run dev
   ```

3. **Build for production:**
   ```bash
   npm run build
   ```

## 🌍 Internationalization

### How it works:
- **Language Detection**: Automatically detects browser language
- **Language Switching**: Use the language switcher in the header
- **Translation Files**: Located in `public/locales/{language}/`
- **Dynamic Content**: All text uses `t('key')` function

### Adding a new translated page:

1. **Create the page component:**
   ```jsx
   // app/new-page/page.jsx
   'use client'
   
   import { useTranslation } from 'next-i18next'
   import { serverSideTranslations } from 'next-i18next/serverSideTranslations'
   
   export default function NewPage() {
     const { t } = useTranslation()
     
     return (
       <div>
         <h1>{t('newPage.title')}</h1>
         <p>{t('newPage.description')}</p>
       </div>
     )
   }
   
   export async function getStaticProps({ locale }) {
     return {
       props: {
         ...(await serverSideTranslations(locale, ['newPage'])),
       },
     }
   }
   ```

2. **Add translations:**
   ```json
   // public/locales/en/newPage.json
   {
     "title": "New Page Title",
     "description": "Page description"
   }
   ```

3. **Add to navigation:**
   ```jsx
   // app/components/Header.jsx
   <Link href="/new-page" className="...">
     {t('nav.newPage')}
   </Link>
   ```

### Translation Keys Structure:
- `common.json` - Common UI elements
- `nav.json` - Navigation items
- `insurance.json` - Insurance-related content
- `payment.json` - Payment and cost summary content
- `progress.json` - Progress bar labels

## 🔧 Configuration

### Next.js Config (`next.config.js`):
```javascript
const { i18n } = require('./next-i18next.config')

const nextConfig = {
  i18n,
  experimental: {
    appDir: true,
  },
  images: {
    domains: ['localhost'],
  },
}
```

### i18n Config (`next-i18next.config.js`):
```javascript
module.exports = {
  i18n: {
    defaultLocale: 'en',
    locales: ['en', 'fr', 'ar', 'es', 'pt', 'ru', 'zh'],
    localeDetection: true,
  },
  localePath: typeof window === 'undefined' ? require('path').resolve('./public/locales') : '/locales',
  reloadOnPrerender: process.env.NODE_ENV === 'development',
}
```

## 🚀 Deployment on Vercel

### 1. **Prepare for deployment:**
   ```bash
   npm run build
   ```

### 2. **Deploy to Vercel:**
   - Connect your GitHub repository to Vercel
   - Vercel will automatically detect Next.js
   - Set environment variables if needed:
     ```
     NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
     NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_key
     ```

### 3. **Custom Domain (Optional):**
   - Add custom domain in Vercel dashboard
   - Configure DNS settings
   - Enable HTTPS

### 4. **Environment Variables:**
   Create `.env.local` for local development:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_key
   ```

## 📱 Component Migration Notes

### Key Changes Made:
1. **Routing**: Replaced React Router with Next.js file-based routing
2. **Navigation**: Updated `useNavigate` to `useRouter` from Next.js
3. **Links**: Replaced `<a>` tags with Next.js `<Link>` components
4. **Search Params**: Updated to use Next.js `useSearchParams`
5. **Client Components**: Added `'use client'` directive where needed
6. **i18n**: Updated to use `next-i18next` instead of `react-i18next`

### Component Structure:
```jsx
'use client'

import { useTranslation } from 'next-i18next'
import { useRouter, useSearchParams } from 'next/navigation'
import Link from 'next/link'

export default function ComponentName() {
  const { t, i18n } = useTranslation()
  const router = useRouter()
  const searchParams = useSearchParams()
  
  // Component logic here
}
```

## 🔍 SEO Optimization

### Meta Tags:
- Each page has proper meta tags
- Open Graph tags for social sharing
- Language-specific meta information

### Server-Side Rendering:
- All pages use `getStaticProps` for SSR
- Translations are loaded server-side
- Improved performance and SEO

## 🎨 Styling

### Tailwind CSS:
- Configuration preserved from original project
- Custom colors maintained (`sky-blue`, etc.)
- Responsive design intact

### Custom Colors:
```javascript
// tailwind.config.js
colors: {
  'sky-blue': '#87CEEB',
  'sky-blue-dark': '#5F9EA0',
  'sky-blue-light': '#B0E0E6',
}
```

## 🗄️ Supabase Integration

### API Routes:
Create API routes in `app/api/` for Supabase operations:

```javascript
// app/api/bookings/route.js
import { createClient } from '@supabase/supabase-js'

export async function POST(request) {
  const supabase = createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY
  )
  
  // Handle booking creation
}
```

### Client Usage:
```javascript
// In components
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY
)
```

## 🐛 Troubleshooting

### Common Issues:

1. **Translation not working:**
   - Check if translation key exists in JSON files
   - Ensure `getStaticProps` includes the namespace
   - Verify `'use client'` directive is present

2. **Routing issues:**
   - Use `useRouter` from `next/navigation`
   - Use `Link` component for internal navigation
   - Check file structure matches route structure

3. **Build errors:**
   - Ensure all components have proper exports
   - Check for missing dependencies
   - Verify TypeScript types if using TS

## 📝 Development Workflow

1. **Adding new features:**
   - Create component in `app/components/`
   - Add translations to JSON files
   - Update navigation if needed
   - Test with different languages

2. **Styling changes:**
   - Use Tailwind classes
   - Add custom styles to `globals.css` if needed
   - Maintain responsive design

3. **Testing:**
   - Test all languages
   - Verify routing works
   - Check mobile responsiveness
   - Test form submissions

## 🎯 Next Steps

1. **Add more languages** by creating new locale folders
2. **Implement Supabase integration** for data persistence
3. **Add analytics** (Google Analytics, etc.)
4. **Optimize images** using Next.js Image component
5. **Add PWA features** if needed
6. **Implement caching strategies**

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review Next.js documentation
3. Check next-i18next documentation
4. Verify all dependencies are installed

---

**Happy coding! 🚗✨** 