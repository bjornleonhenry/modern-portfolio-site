# Modern Portfolio

A comprehensive, modern portfolio website showcasing professional work, skills, and achievements. Built with Next.js and featuring smooth animations, responsive design, and dynamic content integration.

## Preview

![Modern Portfolio](./public/modern-portfolio.png)

[Live Demo](https://modern-portfolio.bjornleonhenry.com)

## Features

- **Comprehensive Sections**: Hero, About, Portfolio, Companies, Talks, Blog, and more
- **Smooth Animations**: Scroll-triggered fade-in animations for enhanced user experience
- **Responsive Design**: Optimized for all devices and screen sizes
- **Dynamic Content**: Integration with Medium RSS feed for blog posts
- **Professional Layout**: Clean, modern design with gradient backgrounds
- **Interactive Elements**: Hover effects, smooth transitions, and engaging visuals
- **SEO Optimized**: Proper meta tags, sitemap, and robots.txt
- **Performance Focused**: Optimized images and efficient code structure

## Tech Stack

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: Radix UI
- **Icons**: Lucide React
- **Animations**: Custom scroll animations
- **Content**: RSS feed integration for blog posts

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/bjornleonhenry/modern-portfolio.git
cd modern-portfolio
```

2. Install dependencies:
```bash
pnpm install
```

3. Run the development server:
```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run ESLint

## Project Structure

```
modern-portfolio/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   │   └── medium-posts/  # RSS feed integration
│   ├── hackathon/         # Hackathon page
│   ├── streaming/         # Streaming page
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Main portfolio page
│   ├── robots.ts          # SEO robots.txt
│   └── sitemap.ts         # SEO sitemap
├── components/            # React components
│   ├── about-section.tsx  # About section component
│   ├── blog-section.tsx   # Blog section component
│   ├── companies-section.tsx # Companies section
│   ├── footer.tsx         # Footer component
│   ├── hero-section.tsx   # Hero section component
│   ├── navbar.tsx         # Navigation component
│   ├── portfolio-section.tsx # Portfolio showcase
│   ├── talks-section.tsx  # Talks and presentations
│   ├── trusted-by-section.tsx # Trust indicators
│   ├── scroll-fade-wrapper.tsx # Animation wrapper
│   ├── ui/               # Reusable UI components
│   └── theme-provider.tsx # Theme context provider
├── contexts/              # React contexts
├── hooks/                # Custom React hooks
├── public/               # Static assets
│   ├── images/           # Portfolio images
│   ├── icons/            # SVG icons
│   └── clients/          # Client logos
└── styles/               # Additional styles
```

## Portfolio Sections

### Hero Section
- Professional introduction with call-to-action
- Gradient background with modern typography
- Key skills and expertise highlights

### About Section
- Personal and professional background
- Skills showcase with visual indicators
- Professional journey and achievements

### Portfolio Section
- Project showcase with detailed descriptions
- High-quality project images and mockups
- Links to live projects and case studies

### Companies Section
- Client and company logos
- Professional relationships and partnerships
- Trust indicators and testimonials

### Talks Section
- Speaking engagements and presentations
- Conference appearances and workshops
- Thought leadership content

### Blog Section
- Integration with Medium RSS feed
- Recent blog posts and articles
- Content marketing showcase

## Customization

To customize this portfolio:

1. **Update Personal Information**: Edit the content in each section component
2. **Replace Images**: Update profile pictures, project images, and client logos
3. **Modify Colors**: Adjust the gradient and color scheme in CSS
4. **Add Projects**: Update the portfolio section with your projects
5. **Configure RSS Feed**: Update the Medium RSS integration for your blog
6. **Update Meta Tags**: Modify SEO information in layout.tsx

## Animation Features

- **Scroll Fade Animations**: Elements fade in as they enter the viewport
- **Staggered Animations**: Sequential animation delays for visual flow
- **Smooth Transitions**: Hover effects and state changes
- **Performance Optimized**: Efficient animation implementation

## SEO Features

- **Meta Tags**: Comprehensive meta descriptions and Open Graph tags
- **Sitemap**: Automatic sitemap generation
- **Robots.txt**: Search engine crawling instructions
- **Structured Data**: Rich snippets for better search visibility

## Performance Optimizations

- **Image Optimization**: Next.js automatic image optimization
- **Code Splitting**: Automatic code splitting for better performance
- **Static Generation**: Pre-rendered pages for faster loading
- **Bundle Optimization**: Minimized bundle size and dependencies

## Deployment

This project is optimized for deployment on Vercel:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Configure environment variables if needed
4. Deploy automatically

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Bjorn Leon Henry**
- Website: [bjornleonhenry.com](https://bjornleonhenry.com)
- GitHub: [@bjornleonhenry](https://github.com/bjornleonhenry)

---

Built with Next.js and deployed on Vercel
