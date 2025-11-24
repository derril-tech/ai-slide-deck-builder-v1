# 🎯 AutoGen Slide Deck Builder
**with Multi-Agent AI Collaboration**

🌐 **See the Live Application**: [https://ai-slide-deck-builder.vercel.app/](https://ai-slide-deck-builder.vercel.app/)

> **Generate, refine, and export complete slide decks using collaborating AutoGen agents. Watch the Outliner and Designer agents work together to create structured, professional presentations—instantly.** ⚡

---

## ✨ Features

### 🎯 **Core Functionality**
- 🤖 **Multi-Agent Collaboration** - Watch Outliner and Designer agents work together in real-time
- 📊 **Intelligent Slide Generation** - AI-powered slide deck creation with structured outlines
- 🎨 **Interactive Slide Editing** - Click any slide to edit titles, bullets, and notes inline
- 🎤 **Voice Input** - Use your microphone to speak your prompts (Speech Recognition API)
- 📝 **Slide Templates & Presets** - Choose from pre-defined templates for quick starts
- 🔄 **Individual Slide Regeneration** - Regenerate specific slides without recreating the entire deck
- ✨ **AI-Powered Slide Refinement** - One-click refinement to improve any slide's content

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Glassmorphism, gradients, micro-animations
- 🌙 **Dark Mode** - Full theme support with smooth transitions
- 📱 **Fully Responsive** - Optimized for desktop, tablet, and mobile (95% mobile-ready)
- ♿ **Accessible** - WCAG AA compliant with keyboard navigation
- 🎯 **Intuitive Interface** - Clean, user-friendly playground experience
- 📊 **Real-Time Streaming** - Watch agents work in real-time with live updates

### 📊 **Dashboard Features**
- 📈 **Usage Statistics** - Total decks, average slides, generation time
- 📝 **Project History** - All past projects with search and filters
- 🔍 **Search & Filter** - Find projects by title, date, or framework
- 👁️ **Quick Actions** - Open in playground, share, or view details
- 📊 **Analytics Dashboard** - Deck performance, usage stats, and agent efficiency metrics

### 🚀 **Advanced Features**
- 📤 **Multi-Format Export** - Export to PDF, PowerPoint, Markdown, or Google Slides
- 👥 **Collaborative Features** - Share projects with team members, real-time collaboration
- 📈 **Agent Timeline** - Visualize each agent's contributions throughout generation
- 🎚️ **Customizable Settings** - Configure slide count, tone, and target audience
- 💾 **Persistent History** - All decks and conversations saved to database
- 🔄 **Background Processing** - Real-time job system with status updates

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework
- **AutoGen** - Multi-agent AI framework (Outliner ↔ Designer)
- **OpenAI API** - GPT-4.1-mini for agent conversations
- **Python 3.11+** - Latest features and performance

### **Frontend** ⚛️
- **Next.js 15.1** - React 19 with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Beautiful component library
- **Framer Motion** - Smooth animations
- **Lucide Icons** - Modern icon set

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time capabilities
- **Upstash Redis** - Serverless job queue & caching

### **External APIs** 🔌
- **Google Slides API** - Export presentations to Google Slides
- **OpenAI API** - GPT-4.1-mini for AI-powered generation

### **Deployment** 🚀
- **Vercel** - Frontend deployment (Next.js)
- **Railway** - Backend deployment (FastAPI)
- **Alternative** - Full-stack deployment options available

---



### 🏠 Landing Page
![Landing Page](public/demo/landing.png)
*Beautiful landing page showcasing the AI-powered slide deck generation*

### 🎮 Playground
![Playground](public/demo/playground.png)
*Interactive playground with real-time agent collaboration and slide preview*

### 📊 Dashboard
![Dashboard](public/demo/dashboard.png)
*Comprehensive dashboard with project history, search, and analytics*

---

## 📖 User Guide

### 🎮 Using the Playground

1. **Describe Your Deck**
   - Enter your slide deck idea in the prompt input
   - 🎤 Use the microphone button for voice input
   - Choose a template for quick starts (optional)

2. **Configure Settings**
   - **Slide Count**: Choose 5-25 slides (default: 12)
   - **Tone**: Select professional, casual, technical, creative, or executive
   - **Target Audience**: Pick investors, team, clients, executives, or general

3. **Watch Agents Work**
   - **Outliner Agent**: Analyzes your brief and proposes slide structure
   - **Designer Agent**: Reviews and refines for clarity and impact
   - **Final Pass**: Outliner incorporates feedback for polished results

4. **Edit & Refine**
   - Click any slide title, bullet, or notes to edit inline
   - Use "Refine" button for AI-powered improvements
   - Use "Regenerate" to recreate specific slides

5. **Export Your Deck**
   - Choose format: Google Slides, PDF, PowerPoint, or Markdown
   - Click "Export" to download or open in Google Slides

### 📊 Using the Dashboard

1. **View Stats**
   - Total decks created
   - Average slides per deck
   - Average generation time
   - Success rate

2. **Search & Filter**
   - Search by project title
   - Filter by date (Last 7 days, 30 days, All time)
   - Sort by creation date

3. **Manage Projects**
   - Click "Open in playground" to continue editing
   - Click "Share" to collaborate with team members
   - View project details and history

4. **Analytics**
   - View agent efficiency metrics
   - Track usage statistics
   - Monitor performance trends

### 🎨 Customization

#### Theme Options
- ☀️ **Light Mode** - Clean, bright interface
- 🌙 **Dark Mode** - Easy on the eyes
- 🖥️ **System** - Follows OS preference

#### Deck Settings
- **Slide Count**: 5-25 slides (slider control)
- **Tone**: Professional, Casual, Technical, Creative, Executive
- **Audience**: Investors, Team, Clients, Executives, General

#### Templates
- 🚀 **Pitch Deck** - Startup pitch presentations
- 📊 **Product Launch** - Product announcement decks
- 📈 **Quarterly Review** - Business review presentations
- 🎓 **Training Deck** - Educational content
- 💼 **Sales Deck** - Sales and marketing presentations

---

## 📝 Notes & Limitations

- **Rate Limiting**: API has basic rate limiting (10 requests per minute per project)
- **Latency**: Typical round-trip for generating a 10-15 slide outline is ~10-15 seconds
- **Google Slides Quota**: Be aware of Google Slides API quotas and limits
- **OpenAI Costs**: AutoGen agents use OpenAI API (GPT-4.1-mini) - monitor usage and costs
- **Idempotency**: Export endpoint is idempotent - repeated exports return the same presentation
- **Mobile Support**: 95% mobile-ready with responsive design and touch-optimized UI

---

## 👨‍💻 Creator

**Created by Derril Filemon**

---

## 🙏 Acknowledgments

- **Microsoft AutoGen** - For the multi-agent AI framework
- **OpenAI** - For GPT-4.1-mini API
- **Supabase** - For database & real-time capabilities
- **Upstash** - For Redis caching
- **Railway** - For backend deployment
- **Vercel** - For Next.js deployment
- **shadcn/ui** - For beautiful components
- **Tailwind CSS** - For utility-first styling

---

## 📞 Support

- 📧 **Email**: support@aislidedeckbuilder.com
- 🐛 **Issues**: [GitHub Issues](https://github.com/derril-tech/ai-slide-deck-builder/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/derril-tech/ai-slide-deck-builder/discussions)

---

<div align="center">

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
