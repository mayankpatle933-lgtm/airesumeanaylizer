<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CareerPilot AI — Your AI Co-Pilot for Career Success</title>
    <meta name="description" content="AI-powered career guidance for resumes, job matching, skill gaps, eligibility checking, and interview preparation.">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        cpNearBlack: '#08090D',
                        cpDarkSurface: '#11131A',
                        cpSurfaceBorder: '#232838',
                        cpOrange: '#FF9F1C',
                        cpMagenta: '#FF3D81',
                        cpLime: '#B8F34A',
                        cpPurple: '#8B5CF6',
                        cpWarmWhite: '#F7F7F4',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    boxShadow: {
                        'glow-orange': '0 0 25px -5px rgba(255, 159, 28, 0.25)',
                        'glow-magenta': '0 0 25px -5px rgba(255, 61, 129, 0.25)',
                        'glow-lime': '0 0 25px -5px rgba(184, 243, 74, 0.25)',
                        'glow-purple': '0 0 25px -5px rgba(139, 92, 246, 0.25)',
                    }
                }
            }
        }
    </script>
    <!-- React & ReactDOM UMD -->
    <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        body {
            background-color: #08090D;
            color: #F7F7F4;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }
        /* Custom scrollbars */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #08090D;
        }
        ::-webkit-scrollbar-thumb {
            background: #232838;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #8B5CF6;
        }
        @media print { body { background: white !important; color: black !important; } body > *:not(#root) { display:none !important; } #resume-preview { display:block !important; width:100% !important; min-height:auto !important; box-shadow:none !important; } nav, button, input, textarea, select { display:none !important; } }
    </style>

<style id="careerpilot-ambient-background">
  :root {
    --cp-scroll-y: 0px;
    --cp-scroll-progress: 0;
  }

  .cp-ambient-bg {
    position: fixed;
    inset: 0;
    z-index: -1;
    pointer-events: none;
    overflow: hidden;
    background:
      radial-gradient(circle at 50% 0%, rgba(139, 92, 246, 0.07), transparent 34%),
      linear-gradient(180deg, #07090e 0%, #090c13 48%, #07090e 100%);
    transform: translateZ(0);
  }

  .cp-ambient-grid {
    position: absolute;
    inset: -15%;
    opacity: .22;
    background-image:
      linear-gradient(rgba(255,255,255,.035) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,.035) 1px, transparent 1px);
    background-size: 72px 72px;
    transform:
      perspective(900px)
      rotateX(58deg)
      translate3d(0, calc(var(--cp-scroll-y) * -0.035), 0);
    transform-origin: center top;
    mask-image: linear-gradient(to bottom, transparent, black 18%, black 72%, transparent);
    -webkit-mask-image: linear-gradient(to bottom, transparent, black 18%, black 72%, transparent);
  }

  .cp-orb {
    position: absolute;
    border-radius: 999px;
    filter: blur(80px);
    will-change: transform;
    mix-blend-mode: screen;
  }

  .cp-orb-a {
    width: 420px;
    height: 420px;
    top: -120px;
    left: -90px;
    background: rgba(110, 75, 180, .16);
    transform: translate3d(
      calc(var(--cp-scroll-progress) * 150px),
      calc(var(--cp-scroll-y) * -0.10),
      0
    );
  }

  .cp-orb-b {
    width: 520px;
    height: 520px;
    top: 24%;
    right: -220px;
    background: rgba(45, 95, 155, .12);
    transform: translate3d(
      calc(var(--cp-scroll-progress) * -120px),
      calc(var(--cp-scroll-y) * 0.08),
      0
    );
  }

  .cp-orb-c {
    width: 360px;
    height: 360px;
    top: 56%;
    left: 18%;
    background: rgba(165, 91, 55, .09);
    transform: translate3d(
      calc(var(--cp-scroll-progress) * 90px),
      calc(var(--cp-scroll-y) * -0.06),
      0
    );
  }

  .cp-orb-d {
    width: 430px;
    height: 430px;
    top: 78%;
    right: 12%;
    background: rgba(104, 73, 151, .10);
    transform: translate3d(
      calc(var(--cp-scroll-progress) * -80px),
      calc(var(--cp-scroll-y) * 0.05),
      0
    );
  }

  .cp-noise {
    position: absolute;
    inset: 0;
    opacity: .025;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.8'/%3E%3C/svg%3E");
  }

  @keyframes cp-float-a {
    0%, 100% { margin-top: 0; }
    50% { margin-top: 28px; }
  }

  @keyframes cp-float-b {
    0%, 100% { margin-top: 0; }
    50% { margin-top: -22px; }
  }

  .cp-orb-a { animation: cp-float-a 13s ease-in-out infinite; }
  .cp-orb-b { animation: cp-float-b 16s ease-in-out infinite; }
  .cp-orb-c { animation: cp-float-a 19s ease-in-out infinite reverse; }
  .cp-orb-d { animation: cp-float-b 17s ease-in-out infinite reverse; }

  @media (max-width: 768px) {
    .cp-orb {
      filter: blur(65px);
      opacity: .72;
    }
    .cp-orb-a { width: 280px; height: 280px; }
    .cp-orb-b { width: 320px; height: 320px; }
    .cp-orb-c, .cp-orb-d { width: 240px; height: 240px; }
    .cp-ambient-grid { opacity: .13; background-size: 58px 58px; }
  }

  @media (prefers-reduced-motion: reduce) {
    .cp-orb {
      animation: none !important;
      transform: none !important;
    }
    .cp-ambient-grid {
      transform: none !important;
    }
  }
</style>

</head>
<body class="bg-[#08090D] text-[#F7F7F4] selection:bg-[#8B5CF6] selection:text-white min-h-screen">
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useMemo, useCallback } = React;

        // Custom Minimal SVG Icons to guarantee dependency-free fast rendering
        const Icon = ({ name, className = "w-5 h-5", size }) => {
            const sizeClass = size ? `w-${size} h-${size}` : className;
            const props = { className: sizeClass, fill: "none", stroke: "currentColor", strokeWidth: "2", strokeLinecap: "round", strokeLinejoin: "round" };
            
            switch (name) {
                case 'compass':
                    return <svg {...props} viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polygon points="16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88 16.24 7.76"/></svg>;
                case 'file-text':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10 9 9 9 8 9"/></svg>;
                case 'briefcase':
                    return <svg {...props} viewBox="0 0 24 24"><rect x="2" y="7" width="20" height="14" rx="2" ry="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg>;
                case 'check-circle':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>;
                case 'trending-up':
                    return <svg {...props} viewBox="0 0 24 24"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>;
                case 'message-square':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>;
                case 'map':
                    return <svg {...props} viewBox="0 0 24 24"><polygon points="1 6 1 22 8 18 16 22 23 18 23 2 16 6 8 2 1 6"/><line x1="8" y1="2" x2="8" y2="18"/><line x1="16" y1="6" x2="16" y2="22"/></svg>;
                case 'layout':
                    return <svg {...props} viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="9" y1="21" x2="9" y2="9"/></svg>;
                case 'user':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>;
                case 'settings':
                    return <svg {...props} viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>;
                case 'kanban':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M6 3v18"/><path d="M12 3v18"/><path d="M18 3v18"/><rect x="8" y="6" width="8" height="4" rx="1"/><rect x="14" y="12" width="8" height="4" rx="1"/></svg>;
                case 'arrow-right':
                    return <svg {...props} viewBox="0 0 24 24"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>;
                case 'chevron-down':
                    return <svg {...props} viewBox="0 0 24 24"><polyline points="6 9 12 15 18 9"/></svg>;
                case 'search':
                    return <svg {...props} viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>;
                case 'plus':
                    return <svg {...props} viewBox="0 0 24 24"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>;
                case 'x':
                    return <svg {...props} viewBox="0 0 24 24"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>;
                case 'sparkles':
                    return <svg {...props} viewBox="0 0 24 24"><path d="m12 3-1.9 5.8a2 2 0 0 1-1.3 1.3L3 12l5.8 1.9a2 2 0 0 1 1.3 1.3L12 21l1.9-5.8a2 2 0 0 1 1.3-1.3L21 12l-5.8-1.9a2 2 0 0 1-1.3-1.3Z"/></svg>;
                case 'alert-circle':
                    return <svg {...props} viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>;
                case 'upload':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>;
                case 'award':
                    return <svg {...props} viewBox="0 0 24 24"><circle cx="12" cy="8" r="7"/><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"/></svg>;
                case 'log-out':
                    return <svg {...props} viewBox="0 0 24 24"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>;
                case 'play':
                    return <svg {...props} viewBox="0 0 24 24"><polygon points="5 3 19 12 5 21 5 3"/></svg>;
                case 'menu':
                    return <svg {...props} viewBox="0 0 24 24"><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/></svg>;
                default:
                    return <svg {...props} viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/></svg>;
            }
        };

        const DEMO_JOBS = [
            {
                id: 'job-1',
                title: 'AI/ML Engineer',
                company: 'InnovateAI Labs',
                location: 'Bengaluru, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.5,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['AIML', 'Computer Science', 'Data Science', 'IT'],
                requiredSkills: ['Python', 'Machine Learning', 'PyTorch', 'SQL'],
                preferredSkills: ['Docker', 'FastAPI', 'MLOps', 'Transformers'],
                description: 'Join our cutting-edge AI product team building LLM pipelines, fine-tuning neural networks, and developing high-throughput ML inference APIs.',
                salaryRange: '₹12 - ₹18 LPA',
                applicationURL: 'https://careers.innovateai.example/jobs/1'
            },
            {
                id: 'job-2',
                title: 'Machine Learning Engineer',
                company: 'DataCorp Solutions',
                location: 'Hyderabad, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 1,
                minimumCGPA: 7.0,
                degree: 'B.Tech / B.E. / M.Tech',
                eligibleBranches: ['AIML', 'Computer Science', 'Data Science', 'Electronics'],
                requiredSkills: ['Python', 'SQL', 'Scikit-Learn', 'Pandas', 'NumPy'],
                preferredSkills: ['AWS', 'Git', 'Deep Learning'],
                description: 'Build predictive modeling architectures for high-frequency financial analytics and automate end-to-end data pipelines.',
                salaryRange: '₹9 - ₹14 LPA',
                applicationURL: 'https://datacorp.example/careers/ml'
            },
            {
                id: 'job-3',
                title: 'Data Scientist',
                company: 'Analytics Pro',
                location: 'Remote',
                workMode: 'Remote',
                experienceMin: 0,
                experienceMax: 3,
                minimumCGPA: 7.0,
                degree: 'B.Tech / B.Sc / M.Sc',
                eligibleBranches: ['Computer Science', 'AIML', 'Data Science', 'Mathematics', 'Statistics'],
                requiredSkills: ['Python', 'SQL', 'Pandas', 'Data Analysis', 'Statistics'],
                preferredSkills: ['Tableau', 'PowerBI', 'A/B Testing', 'Machine Learning'],
                description: 'Translate complex enterprise dataset insights into business decisions using statistical algorithms and exploratory data analysis.',
                salaryRange: '₹10 - ₹16 LPA',
                applicationURL: 'https://analyticspro.example/jobs/ds'
            },
            {
                id: 'job-4',
                title: 'Data Analyst',
                company: 'FinTech Pulse',
                location: 'Mumbai, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.5,
                degree: 'B.Tech / BCA / B.Sc',
                eligibleBranches: ['Any Technical Branch', 'Computer Science', 'IT'],
                requiredSkills: ['SQL', 'Excel', 'Data Analysis', 'Python'],
                preferredSkills: ['PowerBI', 'Tableau', 'R'],
                description: 'Generate quantitative dashboards, monitor risk indicators, and deliver structured SQL queries for product growth metrics.',
                salaryRange: '₹6 - ₹9 LPA',
                applicationURL: 'https://fintechpulse.example/careers'
            },
            {
                id: 'job-5',
                title: 'Software Engineer',
                company: 'TechPulse Systems',
                location: 'Pune, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.0,
                degree: 'B.Tech / B.E. / MCA',
                eligibleBranches: ['Computer Science', 'IT', 'AIML', 'Electronics'],
                requiredSkills: ['Java', 'Data Structures', 'Algorithms', 'SQL'],
                preferredSkills: ['Spring Boot', 'Microservices', 'Git'],
                description: 'Develop distributed microservices, write clean maintainable code, and optimize high-concurrency database queries.',
                salaryRange: '₹8 - ₹13 LPA',
                applicationURL: 'https://techpulse.example/jobs/sde'
            },
            {
                id: 'job-6',
                title: 'Backend Developer',
                company: 'CloudScale Technologies',
                location: 'Bengaluru, India (Remote)',
                workMode: 'Remote',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.0,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT', 'AIML'],
                requiredSkills: ['Node.js', 'TypeScript', 'SQL', 'REST API'],
                preferredSkills: ['Docker', 'PostgreSQL', 'Redis', 'AWS'],
                description: 'Design robust asynchronous APIs, manage cloud relational databases, and implement secure JWT authentication systems.',
                salaryRange: '₹9 - ₹15 LPA',
                applicationURL: 'https://cloudscale.example/careers'
            },
            {
                id: 'job-7',
                title: 'Frontend Developer',
                company: 'UI Crafters Studio',
                location: 'Noida, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.5,
                degree: 'B.Tech / BCA / B.Sc',
                eligibleBranches: ['Computer Science', 'IT', 'Web Development'],
                requiredSkills: ['React', 'JavaScript', 'HTML/CSS', 'Tailwind CSS'],
                preferredSkills: ['Next.js', 'TypeScript', 'Redux', 'Figma'],
                description: 'Craft high-performance pixel-perfect SaaS frontend interfaces with reactive state management and accessible design tokens.',
                salaryRange: '₹7 - ₹12 LPA',
                applicationURL: 'https://uicrafters.example/careers'
            },
            {
                id: 'job-8',
                title: 'Full Stack Developer',
                company: 'OmniApp SaaS',
                location: 'Bengaluru, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.5,
                degree: 'B.Tech / B.E. / MCA',
                eligibleBranches: ['Computer Science', 'IT', 'AIML'],
                requiredSkills: ['React', 'Node.js', 'TypeScript', 'SQL'],
                preferredSkills: ['Next.js', 'PostgreSQL', 'Tailwind CSS', 'Docker'],
                description: 'Own end-to-end user features from frontend component lifecycle to serverless database mutations and server-side rendering.',
                salaryRange: '₹10 - ₹17 LPA',
                applicationURL: 'https://omniapp.example/careers'
            },
            {
                id: 'job-9',
                title: 'Python Developer',
                company: 'PyLogic Systems',
                location: 'Gurugram, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.8,
                degree: 'B.Tech / B.Sc / MCA',
                eligibleBranches: ['Computer Science', 'IT', 'AIML'],
                requiredSkills: ['Python', 'Django', 'SQL', 'REST API'],
                preferredSkills: ['FastAPI', 'Celery', 'PostgreSQL'],
                description: 'Build backend web services, automate data processing scripts, and maintain backend REST integration testing suits.',
                salaryRange: '₹7 - ₹11 LPA',
                applicationURL: 'https://pylogic.example/jobs'
            },
            {
                id: 'job-10',
                title: 'Business Analyst',
                company: 'StrategyCorp Consultants',
                location: 'Mumbai, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.0,
                degree: 'B.Tech / BBA / MBA',
                eligibleBranches: ['Any Technical or Management Branch'],
                requiredSkills: ['Excel', 'SQL', 'Data Analysis', 'Communication'],
                preferredSkills: ['PowerBI', 'Tableau', 'Jira'],
                description: 'Bridge business requirements with technical delivery teams, prepare roadmap documentation, and run workflow analytics.',
                salaryRange: '₹7 - ₹10 LPA',
                applicationURL: 'https://strategycorp.example/careers'
            },
            {
                id: 'job-11',
                title: 'Cloud Engineer',
                company: 'AzureOps Global',
                location: 'Hyderabad, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.2,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT', 'Electronics'],
                requiredSkills: ['Linux', 'Cloud', 'Networking', 'Python'],
                preferredSkills: ['AWS', 'Azure', 'Terraform', 'Docker'],
                description: 'Deploy resilient cloud infrastructure, configure VPC security groups, monitor cluster metrics, and reduce latency.',
                salaryRange: '₹9 - ₹14 LPA',
                applicationURL: 'https://azureops.example/jobs'
            },
            {
                id: 'job-12',
                title: 'DevOps Engineer',
                company: 'DeployFast Infra',
                location: 'Remote',
                workMode: 'Remote',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.0,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['Docker', 'Linux', 'CI/CD', 'Git'],
                preferredSkills: ['Kubernetes', 'Terraform', 'AWS', 'Python'],
                description: 'Automate build deployments through GitHub Actions, manage container orchestration, and enforce site reliability metrics.',
                salaryRange: '₹10 - ₹16 LPA',
                applicationURL: 'https://deployfast.example/careers'
            },
            {
                id: 'job-13',
                title: 'AI Research Associate',
                company: 'DeepMind Labs India',
                location: 'Bengaluru, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 1,
                minimumCGPA: 8.5,
                degree: 'B.Tech / M.Tech / M.Sc',
                eligibleBranches: ['AIML', 'Computer Science', 'Data Science'],
                requiredSkills: ['Python', 'PyTorch', 'Machine Learning', 'Deep Learning'],
                preferredSkills: ['Transformers', 'Computer Vision', 'Research Papers'],
                description: 'Collaborate with senior researchers on state-of-the-art vision-language models, experimental benchmarking, and algorithmic paper submissions.',
                salaryRange: '₹16 - ₹24 LPA',
                applicationURL: 'https://deepmindlabs.example/research'
            },
            {
                id: 'job-14',
                title: 'Cybersecurity Specialist',
                company: 'SecuraNet Global',
                location: 'Chennai, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.0,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT', 'Cybersecurity'],
                requiredSkills: ['Networking', 'Linux', 'Cybersecurity', 'Python'],
                preferredSkills: ['Penetration Testing', 'Wireshark', 'SOC'],
                description: 'Audit network vulnerability profiles, respond to threat incidents, and review IAM policy frameworks across cloud systems.',
                salaryRange: '₹8 - ₹12 LPA',
                applicationURL: 'https://securanet.example/jobs'
            },
            {
                id: 'job-15',
                title: 'Mobile App Developer',
                company: 'AppStudio Mobile',
                location: 'Bengaluru, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.8,
                degree: 'B.Tech / BCA',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['React Native', 'JavaScript', 'Mobile Dev'],
                preferredSkills: ['Flutter', 'TypeScript', 'iOS/Android Native'],
                description: 'Build native-performing cross-platform consumer apps with smooth gesture animations and local offline persistence.',
                salaryRange: '₹8 - ₹13 LPA',
                applicationURL: 'https://appstudio.example/careers'
            },
            {
                id: 'job-16',
                title: 'NLP Engineer',
                company: 'LanguageAI Tech',
                location: 'Remote',
                workMode: 'Remote',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.5,
                degree: 'B.Tech / M.Tech',
                eligibleBranches: ['AIML', 'Computer Science', 'Data Science'],
                requiredSkills: ['Python', 'NLP', 'Machine Learning', 'Transformers'],
                preferredSkills: ['PyTorch', 'Hugging Face', 'LangChain', 'LLMs'],
                description: 'Optimize tokenization pipelines, build custom text classifier models, and fine-tune open-source LLM embeddings for enterprise search.',
                salaryRange: '₹12 - ₹19 LPA',
                applicationURL: 'https://languageai.example/nlp'
            },
            {
                id: 'job-17',
                title: 'Computer Vision Engineer',
                company: 'VisionTech AI',
                location: 'Pune, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.8,
                degree: 'B.Tech / M.Tech',
                eligibleBranches: ['AIML', 'Computer Science', 'Robotics'],
                requiredSkills: ['Python', 'OpenCV', 'PyTorch', 'Computer Vision'],
                preferredSkills: ['YOLO', 'TensorRT', 'C++'],
                description: 'Implement real-time object detection and segmentation models for industrial automated edge camera hardware.',
                salaryRange: '₹11 - ₹17 LPA',
                applicationURL: 'https://visiontech.example/jobs'
            },
            {
                id: 'job-18',
                title: 'Data Engineer',
                company: 'BigData Pipeline Labs',
                location: 'Hyderabad, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.2,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT', 'Data Science'],
                requiredSkills: ['Python', 'SQL', 'Data Pipelines', 'ETL'],
                preferredSkills: ['Spark', 'Airflow', 'Snowflake', 'AWS'],
                description: 'Architect scalable real-time ETL streaming pipelines using Apache Spark and manage enterprise data lakehouses.',
                salaryRange: '₹10 - ₹16 LPA',
                applicationURL: 'https://bigdatapipelines.example/jobs'
            },
            {
                id: 'job-19',
                title: 'QA Automation Engineer',
                company: 'TestMaster Tech',
                location: 'Kochi, India (Remote)',
                workMode: 'Remote',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.5,
                degree: 'B.Tech / BCA',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['Selenium', 'Python', 'Java', 'Testing'],
                preferredSkills: ['Cypress', 'Playwright', 'Postman API'],
                description: 'Design automated web regression suites, execute API functional validation, and manage continuous integration testing pipelines.',
                salaryRange: '₹6 - ₹9 LPA',
                applicationURL: 'https://testmaster.example/careers'
            },
            {
                id: 'job-20',
                title: 'Site Reliability Engineer',
                company: 'ScaleOps Global',
                location: 'Bengaluru, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.5,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['Linux', 'Python', 'Docker', 'Networking'],
                preferredSkills: ['Kubernetes', 'Prometheus', 'Grafana', 'Go'],
                description: 'Ensure 99.99% infrastructure uptime, automate chaos engineering tests, and build incident alerting dashboards.',
                salaryRange: '₹11 - ₹18 LPA',
                applicationURL: 'https://scaleops.example/jobs/sre'
            },
            {
                id: 'job-21',
                title: 'Database Administrator',
                company: 'DataVault Systems',
                location: 'Ahmedabad, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.8,
                degree: 'B.Tech / BCA',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['SQL', 'PostgreSQL', 'MySQL', 'Database Management'],
                preferredSkills: ['MongoDB', 'Backup & Recovery', 'Performance Tuning'],
                description: 'Monitor database query execution plans, execute zero-downtime replication backups, and tune database index structures.',
                salaryRange: '₹6.5 - ₹10 LPA',
                applicationURL: 'https://datavault.example/jobs'
            },
            {
                id: 'job-22',
                title: 'Embedded Systems Engineer',
                company: 'IoT Innovations',
                location: 'Bengaluru, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.5,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Electronics', 'Electrical', 'Computer Science'],
                requiredSkills: ['C', 'C++', 'Embedded Systems', 'Microcontrollers'],
                preferredSkills: ['RTOS', 'IoT Protocols', 'Raspberry Pi / Arduino'],
                description: 'Program low-level microcontroller firmware for smart energy grid sensors and optimize battery draw management.',
                salaryRange: '₹8 - ₹12 LPA',
                applicationURL: 'https://iotinnovations.example/careers'
            },
            {
                id: 'job-23',
                title: 'Solutions Architect - Junior',
                company: 'Enterprise Cloud Solutions',
                location: 'Gurugram, India (Hybrid)',
                workMode: 'Hybrid',
                experienceMin: 1,
                experienceMax: 3,
                minimumCGPA: 7.5,
                degree: 'B.Tech / B.E.',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['Cloud', 'System Design', 'SQL', 'Python'],
                preferredSkills: ['AWS Certified', 'Microservices', 'Security'],
                description: 'Assist principal architects in blueprinting multi-tenant cloud migrations and drafting enterprise system designs.',
                salaryRange: '₹12 - ₹18 LPA',
                applicationURL: 'https://enterprisecloud.example/architects'
            },
            {
                id: 'job-24',
                title: 'Product Manager - Technical Associate',
                company: 'GrowthX Ventures',
                location: 'Bengaluru, India (On-site)',
                workMode: 'On-site',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 7.5,
                degree: 'B.Tech',
                eligibleBranches: ['Any Engineering Branch'],
                requiredSkills: ['Product Analytics', 'SQL', 'User Stories', 'Communication'],
                preferredSkills: ['Figma', 'Jira', 'Data Analysis', 'Agile'],
                description: 'Draft PRDs, conduct competitive user research, analyze funnel conversion drops, and run weekly dev sprint planning.',
                salaryRange: '₹10 - ₹15 LPA',
                applicationURL: 'https://growthx.example/pm'
            },
            {
                id: 'job-25',
                title: 'Frontend Developer (Vue.js / Nuxt)',
                company: 'NextGen Interfaces',
                location: 'Remote',
                workMode: 'Remote',
                experienceMin: 0,
                experienceMax: 2,
                minimumCGPA: 6.5,
                degree: 'B.Tech / BCA / B.Sc',
                eligibleBranches: ['Computer Science', 'IT'],
                requiredSkills: ['JavaScript', 'Vue.js', 'HTML/CSS', 'Tailwind CSS'],
                preferredSkills: ['Nuxt.js', 'TypeScript', 'State Management'],
                description: 'Deliver lightweight modern Web applications with SSR pre-rendering using Vue 3 script setup and Tailwind design systems.',
                salaryRange: '₹7 - ₹11 LPA',
                applicationURL: 'https://nextgeninterfaces.example/jobs'
            }
        ];

        const DEFAULT_DEMO_USER = {
            name: "Alex Sharma",
            email: "demo@careerpilot.ai",
            location: "Bengaluru, India",
            education: {
                degree: "B.Tech / B.E.",
                branch: "AIML",
                college: "National Institute of Technology",
                graduationYear: 2025,
                cgpa: 8.2,
                tenthPercentage: 92.5,
                twelfthPercentage: 89.0
            },
            skills: [
                "Python", "SQL", "Machine Learning", "Pandas", "NumPy",
                "Data Analysis", "React", "JavaScript", "PyTorch", "Git",
                "Data Structures", "HTML/CSS"
            ],
            experienceType: "Fresher",
            internships: [
                {
                    company: "AI Tech Solutions",
                    role: "Machine Learning Intern",
                    duration: "6 Months",
                    description: "Built data preprocessing pipelines and trained XGBoost classification models for churn prediction."
                }
            ],
            projects: [
                {
                    name: "CareerPilot AI Resume Analyzer",
                    description: "Built an end-to-end NLP app extracting skills and matching candidates with job specs.",
                    technologies: "Python, FastAPI, React, PyTorch",
                    githubUrl: "https://github.com/alexsharma/careerpilot",
                    liveUrl: "https://careerpilot-demo.app"
                },
                {
                    name: "Student Performance Predictor",
                    description: "Trained ML regressors on academic performance data achieving 94% accuracy.",
                    technologies: "Python, Scikit-Learn, Pandas, Streamlit",
                    githubUrl: "https://github.com/alexsharma/student-predict",
                    liveUrl: ""
                }
            ],
            preferences: {
                targetRole: "AI/ML Engineer",
                preferredLocations: ["Bengaluru", "Hyderabad", "Remote"],
                workMode: "Hybrid",
                preferredIndustry: "Artificial Intelligence / Software SaaS"
            },
            resumeFileName: "Alex_Sharma_Resume_2025.pdf",
            resumeScore: 82,
            interviewScore: 76
        };

        const EMPTY_USER = {
            name: '', email: '', location: '',
            education: { degree: '', branch: '', college: '', graduationYear: '', cgpa: 0, tenthPercentage: '', twelfthPercentage: '' },
            skills: [], experienceType: 'Fresher', internships: [], projects: [],
            preferences: { targetRole: 'AI/ML Engineer', preferredLocations: [], workMode: 'Any', preferredIndustry: '' },
            resumeFileName: '', resumeScore: 0, interviewScore: 0
        };

        function calculateEligibility(profile, job) {
            let matchedSkills = [];
            let missingSkills = [];
            let failedRequirements = [];
            let matchedRequirements = [];

            // Normalize user skills to lowercase
            const userSkillsLower = (profile.skills || []).map(s => s.toLowerCase().trim());
            
            // 1. Skill Matching
            const reqSkills = job.requiredSkills || [];
            reqSkills.forEach(skill => {
                if (userSkillsLower.includes(skill.toLowerCase().trim())) {
                    matchedSkills.push(skill);
                } else {
                    missingSkills.push(skill);
                }
            });

            const prefSkills = job.preferredSkills || [];
            let matchedPrefSkills = [];
            let missingPrefSkills = [];
            prefSkills.forEach(skill => {
                if (userSkillsLower.includes(skill.toLowerCase().trim())) {
                    matchedPrefSkills.push(skill);
                } else {
                    missingPrefSkills.push(skill);
                }
            });

            // 2. CGPA Check
            const userCGPA = profile.education?.cgpa || 0;
            const cgpaPassed = userCGPA >= job.minimumCGPA;
            if (cgpaPassed) {
                matchedRequirements.push(`CGPA ${userCGPA} meets required minimum (${job.minimumCGPA})`);
            } else {
                failedRequirements.push(`CGPA ${userCGPA} is below required minimum (${job.minimumCGPA})`);
            }

            // 3. Degree / Branch Check
            const userBranch = (profile.education?.branch || '').toLowerCase();
            const isBranchEligible = job.eligibleBranches.some(b => 
                b.toLowerCase().includes('any') || 
                userBranch.includes(b.toLowerCase()) || 
                b.toLowerCase().includes(userBranch)
            );
            if (isBranchEligible) {
                matchedRequirements.push(`Branch '${profile.education?.branch}' is eligible for this role`);
            } else {
                failedRequirements.push(`Branch '${profile.education?.branch}' not in listed eligible branches: ${job.eligibleBranches.join(', ')}`);
            }

            // 4. Calculate Deterministic Match %
            const reqSkillRatio = reqSkills.length > 0 ? (matchedSkills.length / reqSkills.length) : 1;
            const prefSkillRatio = prefSkills.length > 0 ? (matchedPrefSkills.length / prefSkills.length) : 1;
            
            let skillScore = (reqSkillRatio * 0.7 + prefSkillRatio * 0.3) * 60; // 60% weight
            let eduScore = (cgpaPassed ? 20 : 0) + (isBranchEligible ? 20 : 0); // 40% weight
            
            let matchPercentage = Math.round(skillScore + eduScore);
            matchPercentage = Math.min(100, Math.max(10, matchPercentage));

            // Determine Status
            let status = 'NOT_ELIGIBLE';
            let explanation = '';

            if (cgpaPassed && isBranchEligible && reqSkillRatio >= 0.75) {
                status = 'ELIGIBLE';
                explanation = `Strong fit! You satisfy academic requirements and possess ${matchedSkills.length} out of ${reqSkills.length} required key skills.`;
            } else if (cgpaPassed && reqSkillRatio >= 0.5) {
                status = 'ALMOST_ELIGIBLE';
                explanation = `Good potential fit! You meet CGPA thresholds, but need to bridge missing core skills: ${missingSkills.slice(0, 3).join(', ')}.`;
            } else {
                status = 'NOT_ELIGIBLE';
                explanation = `Requirements missing. ${failedRequirements.length > 0 ? failedRequirements[0] : 'Significant skill deficit detected.'}`;
            }

            return {
                status,
                matchPercentage,
                matchedSkills: [...matchedSkills, ...matchedPrefSkills],
                missingSkills: [...missingSkills, ...missingPrefSkills],
                matchedRequirements,
                failedRequirements,
                explanation
            };
        }

        function App() {
            // Local persistence state
            const [userProfile, setUserProfile] = useState(() => {
                const saved = localStorage.getItem('careerpilot_user_v2');
                return saved ? JSON.parse(saved) : EMPTY_USER;
            });

            const [isLoggedIn, setIsLoggedIn] = useState(() => {
                return localStorage.getItem('careerpilot_loggedin') === 'true';
            });

            const [currentRoute, setCurrentRoute] = useState('landing');
            const [selectedJobId, setSelectedJobId] = useState(null);
            const [resumeData, setResumeData] = useState(() => {
                const saved = localStorage.getItem('careerpilot_resume_v2');
                return saved ? JSON.parse(saved) : {
                    basics: { name: '', headline: '', email: '', phone: '', city: '', state: '', country: 'India', linkedin: '', github: '', portfolio: '' },
                    summary: '', targetRole: 'AI/ML Engineer', template: 'ATS Classic', length: '1 Page',
                    school10: { school: '', board: '', city: '', year: '', score: '', achievements: '' },
                    school12: { school: '', board: '', stream: '', city: '', year: '', score: '', subjects: '', achievements: '' },
                    graduation: { degree: '', branch: '', college: '', university: '', city: '', startYear: '', endYear: '', cgpa: '', coursework: '', achievements: '' },
                    skills: [], projects: [], internships: [], experience: [], certifications: [], achievements: [], responsibilities: [], extracurriculars: [], languages: [], links: []
                };
            });
            
            // Applications tracker state
            const [applications, setApplications] = useState(() => {
                const saved = localStorage.getItem('careerpilot_apps');
                return saved ? JSON.parse(saved) : [
                    { id: 'app-1', jobTitle: 'AI/ML Engineer', company: 'InnovateAI Labs', status: 'Interview', dateApplied: '2025-05-10', notes: 'Round 1 Technical scheduled' },
                    { id: 'app-2', jobTitle: 'Machine Learning Engineer', company: 'DataCorp Solutions', status: 'Applied', dateApplied: '2025-05-14', notes: 'Submitted via portal' },
                    { id: 'app-3', jobTitle: 'Data Scientist', company: 'Analytics Pro', status: 'Saved', dateApplied: '2025-05-18', notes: 'Need to tailor resume for NLP' }
                ];
            });

            // Roadmap items progress state
            const [roadmapProgress, setRoadmapProgress] = useState(() => {
                const saved = localStorage.getItem('careerpilot_roadmap');
                return saved ? JSON.parse(saved) : {
                    'step-1': true,
                    'step-2': true,
                    'step-3': false,
                    'step-4': false,
                    'step-5': false
                };
            });

            // Sync state to local storage
            useEffect(() => {
                localStorage.setItem('careerpilot_user_v2', JSON.stringify(userProfile));
            }, [userProfile]);

            useEffect(() => {
                localStorage.setItem('careerpilot_resume_v2', JSON.stringify(resumeData));
            }, [resumeData]);

            useEffect(() => {
                localStorage.setItem('careerpilot_loggedin', isLoggedIn);
            }, [isLoggedIn]);

            useEffect(() => {
                localStorage.setItem('careerpilot_apps', JSON.stringify(applications));
            }, [applications]);

            useEffect(() => {
                localStorage.setItem('careerpilot_roadmap', JSON.stringify(roadmapProgress));
            }, [roadmapProgress]);

            const handleLogout = () => {
                setIsLoggedIn(false);
                setCurrentRoute('landing');
            };

            const handleDemoLogin = () => {
                setUserProfile(DEFAULT_DEMO_USER);
                setIsLoggedIn(true);
                setCurrentRoute('dashboard');
            };

            const calculateCareerReadiness = useMemo(() => {
                const reqCount = userProfile.skills.length;
                const resumePart = (userProfile.resumeScore || 80) * 0.4;
                const skillPart = Math.min(100, reqCount * 7) * 0.4;
                const interviewPart = (userProfile.interviewScore || 70) * 0.2;
                return Math.round(resumePart + skillPart + interviewPart);
            }, [userProfile]);

            return (
                <div className="min-h-screen flex flex-col bg-[#08090D] text-[#F7F7F4]">
                    {/* Navigation Bar */}
                    <NavBar 
                        currentRoute={currentRoute} 
                        setCurrentRoute={setCurrentRoute} 
                        isLoggedIn={isLoggedIn}
                        handleLogout={handleLogout}
                        handleDemoLogin={handleDemoLogin}
                        userName={userProfile.name}
                    />

                    {/* App Main Body View Switching */}
                    <main className="flex-1 flex flex-col">
                        {currentRoute === 'landing' && <LandingPage setCurrentRoute={setCurrentRoute} handleDemoLogin={handleDemoLogin} />}
                        {currentRoute === 'login' && <AuthPage type="login" setCurrentRoute={setCurrentRoute} handleDemoLogin={handleDemoLogin} setIsLoggedIn={setIsLoggedIn} />}
                        {currentRoute === 'signup' && <AuthPage type="signup" setCurrentRoute={setCurrentRoute} handleDemoLogin={handleDemoLogin} setIsLoggedIn={setIsLoggedIn} />}
                        {currentRoute === 'onboarding' && <OnboardingPage userProfile={userProfile} setUserProfile={setUserProfile} setCurrentRoute={setCurrentRoute} />}
                        
                        {/* Dashboard & Inner App Layout Wrapper */}
                        {['dashboard', 'job-matcher', 'job-detail', 'resume-analyzer', 'eligibility', 'skill-gap', 'career-roadmap', 'ai-interviewer', 'resume-builder', 'applications', 'profile', 'settings'].includes(currentRoute) && (
                            <div className="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 grid grid-cols-1 md:grid-cols-12 gap-6">
                                <SidebarNav currentRoute={currentRoute} setCurrentRoute={setCurrentRoute} />
                                
                                <div className="md:col-span-9 lg:col-span-10 flex flex-col gap-6">
                                    {currentRoute === 'dashboard' && (
                                        <DashboardView 
                                            userProfile={userProfile} 
                                            readinessScore={calculateCareerReadiness}
                                            setCurrentRoute={setCurrentRoute} 
                                            setSelectedJobId={setSelectedJobId}
                                            applications={applications}
                                        />
                                    )}
                                    {currentRoute === 'job-matcher' && (
                                        <JobMatcherView 
                                            userProfile={userProfile} 
                                            setSelectedJobId={setSelectedJobId}
                                            setCurrentRoute={setCurrentRoute}
                                            applications={applications}
                                            setApplications={setApplications}
                                        />
                                    )}
                                    {currentRoute === 'job-detail' && (
                                        <JobDetailView 
                                            jobId={selectedJobId} 
                                            userProfile={userProfile} 
                                            setCurrentRoute={setCurrentRoute}
                                            applications={applications}
                                            setApplications={setApplications}
                                        />
                                    )}
                                    {currentRoute === 'resume-analyzer' && (
                                        <ResumeAnalyzerView userProfile={userProfile} setUserProfile={setUserProfile} />
                                    )}
                                    {currentRoute === 'eligibility' && (
                                        <EligibilityView userProfile={userProfile} />
                                    )}
                                    {currentRoute === 'skill-gap' && (
                                        <SkillGapView userProfile={userProfile} setCurrentRoute={setCurrentRoute} />
                                    )}
                                    {currentRoute === 'career-roadmap' && (
                                        <CareerRoadmapView 
                                            userProfile={userProfile} 
                                            roadmapProgress={roadmapProgress}
                                            setRoadmapProgress={setRoadmapProgress}
                                        />
                                    )}
                                    {currentRoute === 'ai-interviewer' && (
                                        <AIInterviewerPage userProfile={userProfile} setUserProfile={setUserProfile} />
                                    )}
                                    {currentRoute === 'resume-builder' && (
                                        <ResumeBuilderView resumeData={resumeData} setResumeData={setResumeData} userProfile={userProfile} setUserProfile={setUserProfile} />
                                    )}
                                    {currentRoute === 'applications' && (
                                        <ApplicationsView applications={applications} setApplications={setApplications} />
                                    )}
                                    {currentRoute === 'profile' && (
                                        <ProfileView userProfile={userProfile} setUserProfile={setUserProfile} />
                                    )}
                                    {currentRoute === 'settings' && (
                                        <SettingsView handleLogout={handleLogout} />
                                    )}
                                </div>
                            </div>
                        )}
                    </main>

                    {/* Global Footer */}
                    <Footer setCurrentRoute={setCurrentRoute} />
                </div>
            );
        }

        function NavBar({ currentRoute, setCurrentRoute, isLoggedIn, handleLogout, handleDemoLogin, userName }) {
            const [mobileMenuOpen, setMobileMenuOpen] = useState(false);

            return (
                <nav className="border-b border-[#232838] bg-[#08090D]/90 backdrop-blur-md sticky top-0 z-50">
                    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
                        {/* Logo */}
                        <div className="flex items-center gap-3 cursor-pointer" onClick={() => setCurrentRoute('landing')}>
                            <div className="w-9 h-9 rounded-xl bg-gradient-to-tr from-[#FF9F1C] via-[#FF3D81] to-[#8B5CF6] p-0.5 flex items-center justify-center shadow-glow-purple">
                                <div className="w-full h-full bg-[#08090D] rounded-[10px] flex items-center justify-center">
                                    <Icon name="compass" className="w-5 h-5 text-[#B8F34A]" />
                                </div>
                            </div>
                            <span className="font-bold text-lg tracking-tight text-[#F7F7F4]">
                                Career<span className="text-transparent bg-clip-text bg-gradient-to-r from-[#FF9F1C] via-[#FF3D81] to-[#B8F34A]">Pilot</span> AI
                            </span>
                        </div>

                        {/* Desktop Nav Items */}
                        <div className="hidden md:flex items-center gap-6 text-sm font-medium text-[#F7F7F4]/80">
                            <button onClick={() => setCurrentRoute('landing')} className={`hover:text-[#FF9F1C] transition ${currentRoute === 'landing' ? 'text-[#FF9F1C]' : ''}`}>Home</button>
                            <button onClick={() => setCurrentRoute('dashboard')} className={`hover:text-[#B8F34A] transition ${currentRoute === 'dashboard' ? 'text-[#B8F34A]' : ''}`}>Dashboard</button>
                            <button onClick={() => setCurrentRoute('job-matcher')} className={`hover:text-[#FF3D81] transition ${currentRoute === 'job-matcher' ? 'text-[#FF3D81]' : ''}`}>Jobs & Matcher</button>
                            <button onClick={() => setCurrentRoute('resume-analyzer')} className={`hover:text-[#8B5CF6] transition ${currentRoute === 'resume-analyzer' ? 'text-[#8B5CF6]' : ''}`}>Resume Intelligence</button>
                            <button onClick={() => setCurrentRoute('ai-interviewer')} className={`hover:text-[#B8F34A] transition ${currentRoute === 'ai-interviewer' ? 'text-[#B8F34A]' : ''}`}>AI Interviewer</button>
                        </div>

                        {/* Auth Buttons */}
                        <div className="hidden md:flex items-center gap-3">
                            {isLoggedIn ? (
                                <div className="flex items-center gap-3">
                                    <button 
                                        onClick={() => setCurrentRoute('dashboard')}
                                        className="text-xs px-3 py-1.5 rounded-lg border border-[#232838] bg-[#11131A] text-[#F7F7F4] hover:border-[#8B5CF6] transition flex items-center gap-2"
                                    >
                                        <div className="w-2 h-2 rounded-full bg-[#B8F34A]"></div>
                                        <span>{userName}</span>
                                    </button>
                                    <button 
                                        onClick={handleLogout}
                                        className="p-2 text-xs rounded-lg border border-[#232838] text-[#F7F7F4]/60 hover:text-white hover:bg-[#11131A] transition"
                                        title="Logout"
                                    >
                                        <Icon name="log-out" className="w-4 h-4" />
                                    </button>
                                </div>
                            ) : (
                                <>
                                    <button 
                                        onClick={() => setCurrentRoute('login')}
                                        className="text-sm px-4 py-2 rounded-lg text-[#F7F7F4] hover:text-[#FF9F1C] transition"
                                    >
                                        Log In
                                    </button>
                                    <button 
                                        onClick={handleDemoLogin}
                                        className="text-sm px-4 py-2 rounded-lg bg-gradient-to-r from-[#FF9F1C] to-[#FF3D81] text-white font-semibold hover:opacity-90 transition shadow-glow-orange flex items-center gap-2"
                                    >
                                        <Icon name="sparkles" className="w-4 h-4" />
                                        Demo Login
                                    </button>
                                </>
                            )}
                        </div>

                        {/* Mobile Menu Button */}
                        <div className="md:hidden">
                            <button onClick={() => setMobileMenuOpen(!mobileMenuOpen)} className="p-2 text-white">
                                <Icon name={mobileMenuOpen ? "x" : "menu"} className="w-6 h-6" />
                            </button>
                        </div>
                    </div>

                    {/* Mobile Dropdown */}
                    {mobileMenuOpen && (
                        <div className="md:hidden border-b border-[#232838] bg-[#11131A] px-4 py-4 space-y-3">
                            <button onClick={() => { setCurrentRoute('landing'); setMobileMenuOpen(false); }} className="block w-full text-left py-2 text-sm text-[#F7F7F4]">Home</button>
                            <button onClick={() => { setCurrentRoute('dashboard'); setMobileMenuOpen(false); }} className="block w-full text-left py-2 text-sm text-[#F7F7F4]">Dashboard</button>
                            <button onClick={() => { setCurrentRoute('job-matcher'); setMobileMenuOpen(false); }} className="block w-full text-left py-2 text-sm text-[#F7F7F4]">Job Matcher</button>
                            <button onClick={() => { setCurrentRoute('resume-analyzer'); setMobileMenuOpen(false); }} className="block w-full text-left py-2 text-sm text-[#F7F7F4]">Resume Intelligence</button>
                            <button onClick={() => { setCurrentRoute('ai-interviewer'); setMobileMenuOpen(false); }} className="block w-full text-left py-2 text-sm text-[#F7F7F4]">AI Interviewer</button>
                            {!isLoggedIn && (
                                <button onClick={() => { handleDemoLogin(); setMobileMenuOpen(false); }} className="w-full text-center py-2.5 rounded-lg bg-[#FF9F1C] text-black font-semibold text-sm">
                                    Instant Demo Experience
                                </button>
                            )}
                        </div>
                    )}
                </nav>
            );
        }

        function EligibilityView({ userProfile }) {
            const [jobId, setJobId] = useState(DEMO_JOBS[0]?.id || '');
            const [customRole, setCustomRole] = useState('');
            const selectedJob = DEMO_JOBS.find(j => j.id === jobId) || DEMO_JOBS[0];
            const result = selectedJob ? calculateEligibility(userProfile, selectedJob) : null;
            const profileReady = Boolean(userProfile.education?.degree || userProfile.education?.branch || (userProfile.skills || []).length);
            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-6 space-y-5">
                        <div>
                            <div className="text-[10px] uppercase tracking-wider text-[#B8F34A] font-bold">Deterministic screening</div>
                            <h1 className="text-2xl font-bold mt-1">Eligibility Engine</h1>
                            <p className="text-sm text-[#F7F7F4]/60 mt-1">Use your actual profile to check academic and skill requirements before applying.</p>
                        </div>
                        <div className="grid md:grid-cols-2 gap-4">
                            <label className="space-y-2 text-xs"><span className="text-[#F7F7F4]/60">Select job specification</span><select value={jobId} onChange={e => setJobId(e.target.value)} className="w-full bg-[#08090D] border border-[#232838] rounded-xl px-3 py-3 text-sm">{DEMO_JOBS.map(j => <option key={j.id} value={j.id}>{j.title} — {j.company}</option>)}</select></label>
                            <label className="space-y-2 text-xs"><span className="text-[#F7F7F4]/60">Optional target role note</span><input value={customRole} onChange={e => setCustomRole(e.target.value)} placeholder="e.g. AI/ML Engineer" className="w-full bg-[#08090D] border border-[#232838] rounded-xl px-3 py-3 text-sm" /></label>
                        </div>
                    </div>
                    {!profileReady ? <div className="bg-[#11131A] border border-[#FF9F1C]/30 rounded-2xl p-8 text-center"><h2 className="text-lg font-bold">Complete your Career Profile first</h2><p className="text-sm text-[#F7F7F4]/60 mt-2">Add degree, branch, CGPA and skills. The engine will then calculate the result from your data.</p></div> : result && (
                        <div className="space-y-5">
                            <div className="grid sm:grid-cols-3 gap-4">
                                <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5"><div className="text-xs text-[#F7F7F4]/50">Decision</div><div className={`text-2xl font-extrabold mt-2 ${result.status === 'ELIGIBLE' ? 'text-[#B8F34A]' : result.status === 'ALMOST_ELIGIBLE' ? 'text-[#FF9F1C]' : 'text-[#FF3D81]'}`}>{result.status.replace('_',' ')}</div></div>
                                <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5"><div className="text-xs text-[#F7F7F4]/50">Match Score</div><div className="text-3xl font-extrabold mt-2">{result.matchPercentage}<span className="text-sm text-[#F7F7F4]/40">/100</span></div></div>
                                <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5"><div className="text-xs text-[#F7F7F4]/50">Role</div><div className="font-bold mt-2">{customRole || selectedJob?.title}</div><div className="text-xs text-[#F7F7F4]/40 mt-1">{selectedJob?.company}</div></div>
                            </div>
                            <div className="grid md:grid-cols-2 gap-5">
                                <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5"><h3 className="font-bold">Passed criteria</h3><ul className="mt-4 space-y-2 text-sm text-[#B8F34A]">{result.matchedRequirements.map((x,i)=><li key={i}>✓ {x}</li>)}{result.matchedSkills.map((x,i)=><li key={'s'+i}>✓ Skill: {x}</li>)}</ul></div>
                                <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5"><h3 className="font-bold">Missing / failed criteria</h3><ul className="mt-4 space-y-2 text-sm text-[#FF3D81]">{result.failedRequirements.map((x,i)=><li key={i}>✕ {x}</li>)}{result.missingSkills.map((x,i)=><li key={'m'+i}>✕ Missing skill: {x}</li>)}</ul></div>
                            </div>
                            <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5"><div className="text-xs uppercase tracking-wider text-[#F7F7F4]/40">Engine explanation</div><p className="text-sm mt-2 text-[#F7F7F4]/80">{result.explanation}</p></div>
                        </div>
                    )}
                </div>
            );
        }

        function ResumeBuilderView({ resumeData, setResumeData, userProfile, setUserProfile }) {
            const steps = ['Basics','Schooling','Graduation','Skills','Projects','Experience','Achievements','Preview'];
            const [step, setStep] = useState(0);
            const update = (section, field, value) => setResumeData(prev => ({...prev, [section]: {...prev[section], [field]: value}}));
            const addItem = (section, template) => setResumeData(prev => ({...prev, [section]: [...(prev[section] || []), template]}));
            const removeItem = (section, index) => setResumeData(prev => ({...prev, [section]: prev[section].filter((_,i)=>i!==index)}));
            const updateArrayItem = (section, index, field, value) => setResumeData(prev => ({...prev, [section]: prev[section].map((item,i)=>i===index?{...item,[field]:value}:item)}));
            const enhanceSummary = () => {
                const b = resumeData.basics;
                const role = resumeData.targetRole || 'technology professional';
                const degree = resumeData.graduation.degree || userProfile.education?.degree || '';
                const skills = resumeData.skills.slice(0,8).join(', ');
                const text = `${degree ? degree + ' ' : ''}${role} candidate with hands-on project experience and a focus on ${skills || 'modern technical skills'}. Seeking opportunities to apply problem-solving, engineering and collaboration skills to build measurable business impact.`;
                setResumeData(prev => ({...prev, summary: text}));
            };
            const syncProfile = () => {
                setUserProfile(prev => ({...prev, name: resumeData.basics.name || prev.name, email: resumeData.basics.email || prev.email, location: [resumeData.basics.city,resumeData.basics.state].filter(Boolean).join(', '), education: {...prev.education, degree: resumeData.graduation.degree || prev.education.degree, branch: resumeData.graduation.branch || prev.education.branch, college: resumeData.graduation.college || prev.education.college, graduationYear: Number(resumeData.graduation.endYear) || prev.education.graduationYear, cgpa: Number(resumeData.graduation.cgpa) || prev.education.cgpa}, skills: resumeData.skills}));
            };
            const printResume = () => window.print();
            const downloadJSON = () => { const blob = new Blob([JSON.stringify(resumeData,null,2)],{type:'application/json'}); const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download=`${(resumeData.basics.name||'CareerPilot')}_Resume_Data.json`; a.click(); URL.revokeObjectURL(a.href); };
            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-6">
                        <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4"><div><div className="text-[10px] uppercase tracking-wider text-[#B8F34A] font-bold">Professional Resume Studio</div><h1 className="text-2xl font-bold mt-1">AI Resume Generator</h1><p className="text-sm text-[#F7F7F4]/60 mt-1">Build one source-of-truth resume from Class 10 through graduation, then tailor it for the target role.</p></div><div className="flex gap-2"><button onClick={syncProfile} className="px-3 py-2 rounded-xl border border-[#232838] text-xs">Sync Profile</button><button onClick={downloadJSON} className="px-3 py-2 rounded-xl border border-[#232838] text-xs">Export Data</button><button onClick={printResume} className="px-3 py-2 rounded-xl bg-[#8B5CF6] text-xs font-bold">Print / Save PDF</button></div></div>
                        <div className="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-2 mt-6">{steps.map((s,i)=><button key={s} onClick={()=>setStep(i)} className={`px-2 py-2 rounded-lg text-[10px] border ${step===i?'bg-[#8B5CF6]/20 border-[#8B5CF6] text-white':'border-[#232838] text-[#F7F7F4]/50'}`}>{i+1}. {s}</button>)}</div>
                    </div>

                    <div className="grid xl:grid-cols-[1.05fr_.95fr] gap-6">
                        <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-6 space-y-5">
                            {step===0 && <>
                                <SectionTitle title="Identity & target" desc="These details appear on the final resume." />
                                <div className="grid sm:grid-cols-2 gap-3">{[['name','Full Name'],['headline','Professional Headline'],['email','Email'],['phone','Phone'],['city','City'],['state','State'],['linkedin','LinkedIn URL'],['github','GitHub URL'],['portfolio','Portfolio URL']].map(([f,l])=><Field key={f} label={l} value={resumeData.basics[f]} onChange={v=>update('basics',f,v)} />)}</div>
                                <Field label="Target Role" value={resumeData.targetRole} onChange={v=>setResumeData(p=>({...p,targetRole:v}))} />
                                <div><label className="text-xs text-[#F7F7F4]/50">Professional Summary</label><textarea value={resumeData.summary} onChange={e=>setResumeData(p=>({...p,summary:e.target.value}))} rows="5" className="mt-1 w-full bg-[#08090D] border border-[#232838] rounded-xl p-3 text-sm" placeholder="Write a concise, factual summary..."/><button onClick={enhanceSummary} className="mt-2 px-3 py-2 rounded-lg border border-[#8B5CF6]/50 text-xs text-[#B8F34A]">Improve wording with AI-ready enhancer</button></div>
                            </>}
                            {step===1 && <><SectionTitle title="School education" desc="Capture Class 10 and 12 details; add optional achievements without fabricating marks."/><h3 className="font-bold text-sm">Class 10</h3><div className="grid sm:grid-cols-2 gap-3">{[['school','School'],['board','Board'],['city','City'],['year','Passing Year'],['score','Percentage / CGPA'],['achievements','Achievements']].map(([f,l])=><Field key={f} label={l} value={resumeData.school10[f]} onChange={v=>update('school10',f,v)} />)}</div><h3 className="font-bold text-sm pt-3">Class 12</h3><div className="grid sm:grid-cols-2 gap-3">{[['school','School'],['board','Board'],['stream','Stream'],['city','City'],['year','Passing Year'],['score','Percentage / CGPA'],['subjects','Major Subjects'],['achievements','Achievements']].map(([f,l])=><Field key={f} label={l} value={resumeData.school12[f]} onChange={v=>update('school12',f,v)} />)}</div></>}
                            {step===2 && <><SectionTitle title="Graduation" desc="Your highest/current degree, branch, university, dates and academic details."/><div className="grid sm:grid-cols-2 gap-3">{[['degree','Degree'],['branch','Specialization / Branch'],['college','College'],['university','University'],['city','Location'],['startYear','Start Year'],['endYear','Expected / End Year'],['cgpa','CGPA'],['coursework','Relevant Coursework'],['achievements','Academic Achievements']].map(([f,l])=><Field key={f} label={l} value={resumeData.graduation[f]} onChange={v=>update('graduation',f,v)} />)}</div></>}
                            {step===3 && <><SectionTitle title="Skills" desc="Only list skills you can actually defend in an interview."/><div className="flex gap-2"><input id="skillInput" placeholder="Python, SQL, React..." className="flex-1 bg-[#08090D] border border-[#232838] rounded-xl px-3 py-2 text-sm"/><button onClick={()=>{const el=document.getElementById('skillInput'); const v=el.value.trim(); if(v){setResumeData(p=>({...p,skills:[...p.skills,v]}));el.value='';}}} className="px-4 rounded-xl bg-[#8B5CF6] text-xs font-bold">Add</button></div><div className="flex flex-wrap gap-2">{resumeData.skills.map((s,i)=><span key={i} className="px-3 py-1.5 rounded-full bg-[#08090D] border border-[#232838] text-xs">{s}<button onClick={()=>setResumeData(p=>({...p,skills:p.skills.filter((_,x)=>x!==i)}))} className="ml-2 text-[#FF3D81]">×</button></span>)}</div></>}
                            {step===4 && <><SectionTitle title="Projects" desc="Turn actual work into evidence-based bullets. AI must never invent technologies or metrics."/>{resumeData.projects.map((p,i)=><ArrayEditor key={i} item={p} fields={['name','description','technologies','githubUrl','liveUrl']} labels={['Project Name','Description','Technologies','GitHub','Live Demo']} onChange={(f,v)=>updateArrayItem('projects',i,f,v)} onRemove={()=>removeItem('projects',i)} />)}<button onClick={()=>addItem('projects',{name:'',description:'',technologies:'',githubUrl:'',liveUrl:''})} className="px-4 py-2 rounded-xl border border-[#232838] text-xs">+ Add Project</button></>}
                            {step===5 && <><SectionTitle title="Internships & experience" desc="Separate internships from formal employment and preserve dates/roles."/><h3 className="font-bold text-sm">Internships</h3>{resumeData.internships.map((p,i)=><ArrayEditor key={i} item={p} fields={['company','role','startDate','endDate','responsibilities','achievements','technologies']} labels={['Company','Role','Start Date','End Date','Responsibilities','Achievements','Technologies']} onChange={(f,v)=>updateArrayItem('internships',i,f,v)} onRemove={()=>removeItem('internships',i)} />)}<button onClick={()=>addItem('internships',{company:'',role:'',startDate:'',endDate:'',responsibilities:'',achievements:'',technologies:''})} className="px-4 py-2 rounded-xl border border-[#232838] text-xs">+ Add Internship</button><h3 className="font-bold text-sm pt-5">Work Experience</h3>{resumeData.experience.map((p,i)=><ArrayEditor key={i} item={p} fields={['company','role','startDate','endDate','responsibilities','achievements','technologies']} labels={['Company','Role','Start Date','End Date','Responsibilities','Achievements','Technologies']} onChange={(f,v)=>updateArrayItem('experience',i,f,v)} onRemove={()=>removeItem('experience',i)} />)}<button onClick={()=>addItem('experience',{company:'',role:'',startDate:'',endDate:'',responsibilities:'',achievements:'',technologies:''})} className="px-4 py-2 rounded-xl border border-[#232838] text-xs">+ Add Experience</button></>}
                            {step===6 && <><SectionTitle title="Certifications, achievements & leadership" desc="Add evidence that strengthens the candidate story."/>{resumeData.certifications.map((p,i)=><ArrayEditor key={i} item={p} fields={['name','issuer','date','credentialUrl']} labels={['Certification','Issuer','Issue Date','Credential URL']} onChange={(f,v)=>updateArrayItem('certifications',i,f,v)} onRemove={()=>removeItem('certifications',i)} />)}<button onClick={()=>addItem('certifications',{name:'',issuer:'',date:'',credentialUrl:''})} className="px-4 py-2 rounded-xl border border-[#232838] text-xs">+ Add Certification</button><div className="h-px bg-[#232838] my-3"/>{resumeData.achievements.map((p,i)=><ArrayEditor key={i} item={p} fields={['title','description','date','organization']} labels={['Achievement','Description','Date','Organization']} onChange={(f,v)=>updateArrayItem('achievements',i,f,v)} onRemove={()=>removeItem('achievements',i)} />)}<button onClick={()=>addItem('achievements',{title:'',description:'',date:'',organization:''})} className="px-4 py-2 rounded-xl border border-[#232838] text-xs">+ Add Achievement</button></>}
                            {step===7 && <><SectionTitle title="Finalization" desc="Choose the target role and print a clean A4 resume. Use the preview to verify every fact."/><div className="grid sm:grid-cols-2 gap-3"><label className="text-xs text-[#F7F7F4]/50">Template<select value={resumeData.template} onChange={e=>setResumeData(p=>({...p,template:e.target.value}))} className="mt-1 w-full bg-[#08090D] border border-[#232838] rounded-xl p-3 text-sm"><option>ATS Classic</option><option>Modern Professional</option><option>Technical</option><option>Academic</option></select></label><label className="text-xs text-[#F7F7F4]/50">Length<select value={resumeData.length} onChange={e=>setResumeData(p=>({...p,length:e.target.value}))} className="mt-1 w-full bg-[#08090D] border border-[#232838] rounded-xl p-3 text-sm"><option>1 Page</option><option>2 Pages</option></select></label></div><div className="p-4 rounded-xl bg-[#08090D] border border-[#B8F34A]/20 text-xs text-[#F7F7F4]/60">ATS rule: keep section headings standard, avoid tables/graphics in the final ATS template, and only include keywords that are supported by your actual profile.</div></>}
                            <div className="flex justify-between pt-4 border-t border-[#232838]"><button disabled={step===0} onClick={()=>setStep(Math.max(0,step-1))} className="px-4 py-2 rounded-xl border border-[#232838] text-xs disabled:opacity-30">Previous</button><button onClick={()=>setStep(Math.min(steps.length-1,step+1))} className="px-5 py-2 rounded-xl bg-[#8B5CF6] text-xs font-bold">{step===steps.length-1?'Done':'Next'}</button></div>
                        </div>
                        <ResumePreview data={resumeData} />
                    </div>
                </div>
            );
        }

        const SectionTitle = ({title, desc}) => <div><h2 className="text-lg font-bold">{title}</h2><p className="text-xs text-[#F7F7F4]/50 mt-1">{desc}</p></div>;
        const Field = ({label,value,onChange}) => <label className="text-xs text-[#F7F7F4]/50">{label}<input value={value ?? ''} onChange={e=>onChange(e.target.value)} className="mt-1 w-full bg-[#08090D] border border-[#232838] rounded-xl px-3 py-2.5 text-sm text-[#F7F7F4]" /></label>;
        const ArrayEditor = ({item,fields,labels,onChange,onRemove}) => <div className="p-4 rounded-xl bg-[#08090D] border border-[#232838] space-y-3">{fields.map((f,i)=><Field key={f} label={labels[i]} value={item[f]} onChange={v=>onChange(f,v)} />)}<button onClick={onRemove} className="text-xs text-[#FF3D81]">Remove</button></div>;
        function ResumePreview({data}) {
            const b=data.basics, g=data.graduation;
            return <div className="bg-white text-black rounded-2xl p-7 min-h-[800px] shadow-2xl print:shadow-none print:rounded-none" id="resume-preview">
                <div className="border-b-2 border-black pb-3"><h1 className="text-3xl font-extrabold">{b.name || 'Your Name'}</h1><div className="font-semibold text-sm">{b.headline || data.targetRole || 'Professional Title'}</div><div className="text-[10px] mt-2">{[b.email,b.phone,b.city,b.state].filter(Boolean).join(' | ')}</div><div className="text-[10px] mt-1">{[b.linkedin,b.github,b.portfolio].filter(Boolean).join(' | ')}</div></div>
                {data.summary && <ResumeSection title="PROFESSIONAL SUMMARY"><p className="text-[11px] leading-relaxed">{data.summary}</p></ResumeSection>}
                {data.skills.length>0 && <ResumeSection title="TECHNICAL SKILLS"><p className="text-[11px]"><b>Skills:</b> {data.skills.join(', ')}</p></ResumeSection>}
                {(data.graduation.degree||g.college) && <ResumeSection title="EDUCATION"><b className="text-[12px]">{g.degree} {g.branch ? `— ${g.branch}`:''}</b><div className="text-[11px]">{g.college}{g.university?` | ${g.university}`:''} {g.endYear?` | ${g.endYear}`:''}{g.cgpa?` | CGPA ${g.cgpa}`:''}</div>{data.school12.school&&<div className="text-[11px] mt-2"><b>Class 12:</b> {data.school12.school}, {data.school12.board} — {data.school12.score}</div>}{data.school10.school&&<div className="text-[11px]"><b>Class 10:</b> {data.school10.school}, {data.school10.board} — {data.school10.score}</div>}</ResumeSection>}
                {data.projects.length>0 && <ResumeSection title="PROJECTS">{data.projects.map((p,i)=><div key={i} className="mb-2"><b className="text-[11px]">{p.name}</b>{p.technologies&&<span className="text-[10px]"> — {p.technologies}</span>}<div className="text-[10px] leading-relaxed">{p.description}</div></div>)}</ResumeSection>}
                {data.internships.length>0 && <ResumeSection title="INTERNSHIPS">{data.internships.map((p,i)=><div key={i} className="mb-2"><b className="text-[11px]">{p.role}</b> — <span className="text-[11px]">{p.company}</span><div className="text-[10px]">{[p.startDate,p.endDate].filter(Boolean).join(' — ')}</div><div className="text-[10px]">{p.responsibilities}</div></div>)}</ResumeSection>}
                {data.experience.length>0 && <ResumeSection title="EXPERIENCE">{data.experience.map((p,i)=><div key={i} className="mb-2"><b className="text-[11px]">{p.role}</b> — {p.company}<div className="text-[10px]">{[p.startDate,p.endDate].filter(Boolean).join(' — ')}</div><div className="text-[10px]">{p.responsibilities}</div></div>)}</ResumeSection>}
                {data.certifications.length>0 && <ResumeSection title="CERTIFICATIONS">{data.certifications.map((p,i)=><div key={i} className="text-[10px]">• {p.name} — {p.issuer} {p.date&&`(${p.date})`}</div>)}</ResumeSection>}
                {data.achievements.length>0 && <ResumeSection title="ACHIEVEMENTS">{data.achievements.map((p,i)=><div key={i} className="text-[10px] mb-1">• <b>{p.title}</b> — {p.description}</div>)}</ResumeSection>}
            </div>;
        }
        const ResumeSection=({title,children})=><section className="mt-4"><h2 className="text-[11px] font-extrabold border-b border-gray-300 pb-1 mb-2">{title}</h2>{children}</section>;

        function SidebarNav({ currentRoute, setCurrentRoute }) {
            const navItems = [
                { id: 'dashboard', label: 'Overview Dashboard', icon: 'layout' },
                { id: 'job-matcher', label: 'Job Matcher & Search', icon: 'briefcase' },
                { id: 'resume-analyzer', label: 'Resume Intelligence', icon: 'file-text' },
                { id: 'resume-builder', label: 'AI Resume Generator', icon: 'file-text' },
                { id: 'eligibility', label: 'Eligibility Engine', icon: 'check-circle' },
                { id: 'skill-gap', label: 'Skill Gap Analysis', icon: 'trending-up' },
                { id: 'career-roadmap', label: 'Career Roadmap', icon: 'map' },
                { id: 'ai-interviewer', label: 'AI Interview Prep', icon: 'message-square' },
                { id: 'applications', label: 'Application Tracker', icon: 'kanban' },
                { id: 'profile', label: 'Career Profile', icon: 'user' },
                { id: 'settings', label: 'Settings', icon: 'settings' },
            ];

            return (
                <div className="md:col-span-3 lg:col-span-2 space-y-1 bg-[#11131A] p-3 rounded-2xl border border-[#232838] h-fit">
                    <div className="px-3 py-2 text-[10px] font-bold tracking-wider text-[#F7F7F4]/40 uppercase">
                        Career Co-Pilot
                    </div>
                    {navItems.map(item => {
                        const active = currentRoute === item.id;
                        return (
                            <button
                                key={item.id}
                                onClick={() => setCurrentRoute(item.id)}
                                className={`w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-xs font-medium transition ${
                                    active 
                                        ? 'bg-gradient-to-r from-[#8B5CF6]/20 to-[#FF3D81]/20 border border-[#8B5CF6]/50 text-[#F7F7F4]' 
                                        : 'text-[#F7F7F4]/70 hover:bg-[#232838]/50 hover:text-white'
                                }`}
                            >
                                <Icon name={item.icon} className={`w-4 h-4 ${active ? 'text-[#B8F34A]' : 'text-[#F7F7F4]/50'}`} />
                                <span className="truncate">{item.label}</span>
                            </button>
                        );
                    })}
                </div>
            );
        }

        function LandingPage({ setCurrentRoute, handleDemoLogin }) {
            const [faqOpen, setFaqOpen] = useState({});

            const toggleFaq = (idx) => {
                setFaqOpen(prev => ({ ...prev, [idx]: !prev[idx] }));
            };

            const faqs = [
                { q: "What does CareerPilot AI analyze?", a: "CareerPilot AI analyzes your education, degree, CGPA, technical and soft skills, past projects, and uploaded resume against structured requirement sets from 25+ software industry job profiles." },
                { q: "How is job eligibility calculated?", a: "Our deterministic eligibility engine checks mandatory criteria (minimum CGPA, degree, branch) and evaluates skill coverage ratios, outputting exact ELIGIBLE, ALMOST_ELIGIBLE, or NOT_ELIGIBLE statuses with clear explanations." },
                { q: "Can I use CareerPilot without an AI API key or Supabase?", a: "Yes! CareerPilot AI features zero-config Demo Mode out of the box, running full interactive simulation engines locally in memory without requiring external backend or API credentials." },
                { q: "Can I upload my resume for instant analysis?", a: "Yes. The Resume Intelligence module inspects formatting, keywords, project descriptions, and technical terms to generate an ATS-style score with actionable improvements." },
            ];

            return (
                <div className="space-y-20 pb-20">
                    {/* Hero Section */}
                    <section className="relative pt-12 pb-8 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
                        <div className="absolute top-1/4 left-1/2 -translate-x-1/2 w-96 h-96 bg-gradient-to-tr from-[#FF9F1C]/20 via-[#FF3D81]/20 to-[#8B5CF6]/20 rounded-full blur-3xl pointer-events-none"></div>
                        
                        <div className="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                            <div className="lg:col-span-6 space-y-6 text-center lg:text-left">
                                <div className="inline-flex items-center gap-2 px-3 py-1.5 rounded-full border border-[#232838] bg-[#11131A] text-xs font-mono text-[#B8F34A]">
                                    <Icon name="sparkles" className="w-3.5 h-3.5 text-[#FF9F1C]" />
                                    <span>AI Career Intelligence Platform v2.0</span>
                                </div>
                                
                                <h1 className="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight text-[#F7F7F4]">
                                    Your AI Co-Pilot for <span className="text-transparent bg-clip-text bg-gradient-to-r from-[#FF9F1C] via-[#FF3D81] to-[#B8F34A]">Career Success</span>
                                </h1>
                                
                                <p className="text-base sm:text-lg text-[#F7F7F4]/70 max-w-2xl mx-auto lg:mx-0">
                                    Analyze your profile, discover suitable jobs, identify skill gaps, improve your resume, and prepare for technical interviews with deterministic AI guidance.
                                </p>
                                
                                <div className="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                                    <button 
                                        onClick={handleDemoLogin}
                                        className="px-6 py-3.5 rounded-xl bg-gradient-to-r from-[#FF9F1C] via-[#FF3D81] to-[#8B5CF6] text-white font-semibold text-sm shadow-glow-orange hover:opacity-95 transition flex items-center justify-center gap-2"
                                    >
                                        <Icon name="sparkles" className="w-4 h-4" />
                                        Launch Demo Dashboard
                                    </button>
                                    <button 
                                        onClick={() => setCurrentRoute('onboarding')}
                                        className="px-6 py-3.5 rounded-xl border border-[#232838] bg-[#11131A] text-[#F7F7F4] font-semibold text-sm hover:border-[#8B5CF6] transition flex items-center justify-center gap-2"
                                    >
                                        Build Profile & Resume
                                    </button>
                                </div>
                            </div>

                            {/* Hero Product Dashboard Preview Visual */}
                            <div className="lg:col-span-6">
                                <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-5 shadow-2xl space-y-4 relative overflow-hidden">
                                    <div className="flex items-center justify-between border-b border-[#232838] pb-3">
                                        <div className="flex items-center gap-2">
                                            <div className="w-3 h-3 rounded-full bg-[#FF3D81]"></div>
                                            <div className="w-3 h-3 rounded-full bg-[#FF9F1C]"></div>
                                            <div className="w-3 h-3 rounded-full bg-[#B8F34A]"></div>
                                            <span className="text-xs font-mono text-[#F7F7F4]/50 ml-2">careerpilot.ai/preview</span>
                                        </div>
                                        <span className="text-[10px] font-mono px-2 py-0.5 rounded bg-[#8B5CF6]/20 text-[#8B5CF6]">LIVE DEMO PREVIEW</span>
                                    </div>

                                    {/* Preview Metrics Grid */}
                                    <div className="grid grid-cols-2 sm:grid-cols-4 gap-3">
                                        <div className="bg-[#08090D] p-3 rounded-xl border border-[#232838]">
                                            <div className="text-[10px] text-[#F7F7F4]/50">Resume Score</div>
                                            <div className="text-xl font-bold text-[#B8F34A]">82/100</div>
                                        </div>
                                        <div className="bg-[#08090D] p-3 rounded-xl border border-[#232838]">
                                            <div className="text-[10px] text-[#F7F7F4]/50">Top Job Match</div>
                                            <div className="text-xl font-bold text-[#FF9F1C]">95%</div>
                                        </div>
                                        <div className="bg-[#08090D] p-3 rounded-xl border border-[#232838]">
                                            <div className="text-[10px] text-[#F7F7F4]/50">Total Skills</div>
                                            <div className="text-xl font-bold text-[#FF3D81]">18 Verified</div>
                                        </div>
                                        <div className="bg-[#08090D] p-3 rounded-xl border border-[#232838]">
                                            <div className="text-[10px] text-[#F7F7F4]/50">Interview Score</div>
                                            <div className="text-xl font-bold text-[#8B5CF6]">76% Avg</div>
                                        </div>
                                    </div>

                                    {/* Top Recommended Job Card in Hero */}
                                    <div className="bg-[#08090D] p-4 rounded-xl border border-[#232838] space-y-2">
                                        <div className="flex items-center justify-between">
                                            <span className="text-xs font-semibold text-[#F7F7F4]">AI/ML Engineer</span>
                                            <span className="text-[10px] px-2 py-0.5 rounded-full bg-[#B8F34A]/20 text-[#B8F34A] font-medium">ELIGIBLE • 95% Match</span>
                                        </div>
                                        <p className="text-xs text-[#F7F7F4]/60">InnovateAI Labs • Bengaluru, India • ₹12 - ₹18 LPA</p>
                                        <div className="flex flex-wrap gap-1 pt-1">
                                            <span className="text-[10px] px-2 py-0.5 rounded bg-[#232838] text-[#B8F34A]">✓ Python</span>
                                            <span className="text-[10px] px-2 py-0.5 rounded bg-[#232838] text-[#B8F34A]">✓ Machine Learning</span>
                                            <span className="text-[10px] px-2 py-0.5 rounded bg-[#232838] text-[#B8F34A]">✓ PyTorch</span>
                                            <span className="text-[10px] px-2 py-0.5 rounded bg-[#232838] text-[#FF9F1C]">Missing: Docker</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </section>

                    {/* Trust & Statistics Section */}
                    <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                        <div className="bg-[#11131A] border border-[#232838] rounded-2xl p-6 grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
                            <div>
                                <div className="text-2xl sm:text-3xl font-extrabold text-[#FF9F1C]">10,000+</div>
                                <div className="text-xs text-[#F7F7F4]/60 mt-1">Profile Analyses (Demo)</div>
                            </div>
                            <div>
                                <div className="text-2xl sm:text-3xl font-extrabold text-[#FF3D81]">50,000+</div>
                                <div className="text-xs text-[#F7F7F4]/60 mt-1">Resume Audits (Demo)</div>
                            </div>
                            <div>
                                <div className="text-2xl sm:text-3xl font-extrabold text-[#B8F34A]">5,000+</div>
                                <div className="text-xs text-[#F7F7F4]/60 mt-1">Interview Sessions (Demo)</div>
                            </div>
                            <div>
                                <div className="text-2xl sm:text-3xl font-extrabold text-[#8B5CF6]">85%</div>
                                <div className="text-xs text-[#F7F7F4]/60 mt-1">Success Metric (Demo)</div>
                            </div>
                        </div>
                    </section>

                    {/* Core Features Grid */}
                    <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
                        <div className="text-center space-y-2">
                            <h2 className="text-2xl sm:text-3xl font-bold text-[#F7F7F4]">End-to-End Career Acceleration Tools</h2>
                            <p className="text-sm text-[#F7F7F4]/60">Everything you need to move from fresher/student to hired software professional.</p>
                        </div>

                        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                            {[
                                { title: "AI Resume Intelligence", icon: "file-text", color: "text-[#FF9F1C]", route: "resume-analyzer", desc: "Analyze an uploaded resume for structure, keywords, ATS compatibility, strengths and actionable fixes." },
                                { title: "Deterministic Job Matcher", icon: "briefcase", color: "text-[#FF3D81]", route: "job-matcher", desc: "Match your real education, skills, preferences and experience against structured job requirements." },
                                { title: "Eligibility Engine", icon: "check-circle", color: "text-[#B8F34A]", route: "eligibility", desc: "Evaluate degree, branch, CGPA and skills with transparent pass/fail reasoning before you apply." },
                                { title: "Skill Gap Analyzer", icon: "trending-up", color: "text-[#8B5CF6]", route: "skill-gap", desc: "Compare your current stack with target roles and turn missing skills into a prioritized learning plan." },
                                { title: "AI Technical Interviewer", icon: "message-square", color: "text-[#FF9F1C]", route: "ai-interviewer", desc: "Run role-specific technical interviews with question difficulty, answer evaluation and performance history." },
                                { title: "Dynamic Career Roadmap", icon: "map", color: "text-[#B8F34A]", route: "career-roadmap", desc: "Generate a profile-driven roadmap with milestones, progress tracking and concrete next actions." },
                                { title: "AI Resume Generator", icon: "file-text", color: "text-[#8B5CF6]", route: "resume-builder", desc: "Build an ATS-ready resume from Class 10 through graduation, projects, internships, skills and achievements." },
                            ].map((feat) => (
                                <button key={feat.route} type="button" onClick={() => setCurrentRoute(feat.route)} className="group text-left bg-[#11131A] border border-[#232838] p-6 rounded-2xl space-y-3 hover:border-[#8B5CF6]/60 hover:-translate-y-1 transition-all focus:outline-none focus:ring-2 focus:ring-[#8B5CF6]">
                                    <div className="flex items-start justify-between">
                                        <div className="w-10 h-10 rounded-xl bg-[#08090D] border border-[#232838] flex items-center justify-center">
                                            <Icon name={feat.icon} className={`w-5 h-5 ${feat.color}`} />
                                        </div>
                                        <span className="w-8 h-8 rounded-full border border-[#232838] flex items-center justify-center text-[#F7F7F4]/50 group-hover:text-[#B8F34A] group-hover:border-[#B8F34A]/50 transition"><Icon name="arrow-right" className="w-4 h-4" /></span>
                                    </div>
                                    <h3 className="font-semibold text-lg text-[#F7F7F4]">{feat.title}</h3>
                                    <p className="text-xs text-[#F7F7F4]/60 leading-relaxed">{feat.desc}</p>
                                    <div className="text-[10px] uppercase tracking-wider text-[#F7F7F4]/35 group-hover:text-[#B8F34A]">Open tool →</div>
                                </button>
                            ))}
                        </div>
                    </section>

                    {/* How It Works Section */}
                    <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
                        <div className="text-center space-y-2">
                            <h2 className="text-2xl sm:text-3xl font-bold text-[#F7F7F4]">How CareerPilot Works</h2>
                            <p className="text-sm text-[#F7F7F4]/60">5 simple steps to launch your dream technology career</p>
                        </div>

                        <div className="grid grid-cols-1 md:grid-cols-5 gap-4">
                            {[
                                { step: "01", title: "Create Profile", desc: "Set up basic candidate details & career targets" },
                                { step: "02", title: "Add Skills", desc: "List programming, web, data, and cloud skills" },
                                { step: "03", title: "Upload Resume", desc: "Submit PDF or draft for AI keyword extraction" },
                                { step: "04", title: "Analyze Fit", desc: "Run eligibility matching against 25+ job roles" },
                                { step: "05", title: "Get Roadmap", desc: "Follow custom step-by-step learning modules" },
                            ].map((item, idx) => (
                                <div key={idx} className="bg-[#11131A] border border-[#232838] p-4 rounded-xl text-center space-y-2 relative">
                                    <div className="text-xs font-mono font-bold text-[#B8F34A]">{item.step}</div>
                                    <div className="font-semibold text-sm text-[#F7F7F4]">{item.title}</div>
                                    <div className="text-xs text-[#F7F7F4]/60">{item.desc}</div>
                                </div>
                            ))}
                        </div>
                    </section>

                    {/* FAQ Section */}
                    <section className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
                        <h2 className="text-2xl sm:text-3xl font-bold text-center text-[#F7F7F4]">Frequently Asked Questions</h2>
                        <div className="space-y-3">
                            {faqs.map((faq, idx) => (
                                <div key={idx} className="bg-[#11131A] border border-[#232838] rounded-xl overflow-hidden">
                                    <button 
                                        onClick={() => toggleFaq(idx)}
                                        className="w-full text-left p-4 flex items-center justify-between font-semibold text-sm text-[#F7F7F4] hover:text-[#FF9F1C]"
                                    >
                                        <span>{faq.q}</span>
                                        <Icon name="chevron-down" className={`w-4 h-4 transition-transform ${faqOpen[idx] ? 'rotate-180 text-[#FF9F1C]' : ''}`} />
                                    </button>
                                    {faqOpen[idx] && (
                                        <div className="p-4 pt-0 text-xs text-[#F7F7F4]/70 border-t border-[#232838]/50 leading-relaxed">
                                            {faq.a}
                                        </div>
                                    )}
                                </div>
                            ))}
                        </div>
                    </section>

                    {/* CTA Section */}
                    <section className="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                        <div className="bg-gradient-to-r from-[#11131A] via-[#232838] to-[#11131A] border border-[#8B5CF6]/40 p-8 sm:p-12 rounded-3xl text-center space-y-6 shadow-glow-purple">
                            <h2 className="text-3xl sm:text-4xl font-extrabold text-[#F7F7F4]">Know where you stand. Know what to do next.</h2>
                            <p className="text-sm sm:text-base text-[#F7F7F4]/70 max-w-xl mx-auto">Create your profile, build a professional resume, and connect the platform to production services when ready.</p>
                            <button 
                                onClick={handleDemoLogin}
                                className="px-8 py-4 rounded-xl bg-gradient-to-r from-[#FF9F1C] to-[#B8F34A] text-black font-bold text-sm shadow-glow-lime hover:opacity-95 transition"
                            >
                                Build My Career Profile Now
                            </button>
                        </div>
                    </section>
                </div>
            );
        }

        function AuthPage({ type, setCurrentRoute, handleDemoLogin, setIsLoggedIn }) {
            const [email, setEmail] = useState('');
            const [password, setPassword] = useState('');

            const handleSubmit = (e) => {
                e.preventDefault();
                setIsLoggedIn(true);
                setCurrentRoute('dashboard');
            };

            return (
                <div className="flex-1 flex items-center justify-center p-4">
                    <div className="w-full max-w-md bg-[#11131A] border border-[#232838] rounded-2xl p-8 space-y-6">
                        <div className="text-center space-y-2">
                            <h2 className="text-2xl font-bold text-[#F7F7F4]">
                                {type === 'login' ? 'Log in to CareerPilot' : 'Create CareerPilot Account'}
                            </h2>
                            <p className="text-xs text-[#F7F7F4]/60">Access your personalized career dashboard & eligibility engine</p>
                        </div>

                        <form onSubmit={handleSubmit} className="space-y-4">
                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Email Address</label>
                                <input 
                                    type="email" 
                                    value={email}
                                    onChange={e => setEmail(e.target.value)}
                                    placeholder="alex@example.com"
                                    required
                                    className="w-full px-3 py-2.5 rounded-xl bg-[#08090D] border border-[#232838] text-sm text-[#F7F7F4] focus:outline-none focus:border-[#8B5CF6]"
                                />
                            </div>
                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Password</label>
                                <input 
                                    type="password" 
                                    value={password}
                                    onChange={e => setPassword(e.target.value)}
                                    placeholder="••••••••"
                                    required
                                    className="w-full px-3 py-2.5 rounded-xl bg-[#08090D] border border-[#232838] text-sm text-[#F7F7F4] focus:outline-none focus:border-[#8B5CF6]"
                                />
                            </div>

                            <button 
                                type="submit"
                                className="w-full py-3 rounded-xl bg-[#8B5CF6] text-white font-semibold text-sm hover:bg-[#8B5CF6]/90 transition"
                            >
                                {type === 'login' ? 'Sign In' : 'Create Account'}
                            </button>
                        </form>

                        <div className="relative flex items-center justify-center my-4">
                            <div className="border-t border-[#232838] w-full"></div>
                            <span className="bg-[#11131A] px-3 text-[10px] text-[#F7F7F4]/40 uppercase">OR</span>
                        </div>

                        <button 
                            onClick={handleDemoLogin}
                            className="w-full py-3 rounded-xl border border-[#FF9F1C] bg-[#FF9F1C]/10 text-[#FF9F1C] font-semibold text-sm hover:bg-[#FF9F1C]/20 transition flex items-center justify-center gap-2"
                        >
                            <Icon name="sparkles" className="w-4 h-4" />
                            Continue with Demo Account (Alex Sharma)
                        </button>
                    </div>
                </div>
            );
        }

        function OnboardingPage({ userProfile, setUserProfile, setCurrentRoute }) {
            const [step, setStep] = useState(1);
            const [formData, setFormData] = useState({ ...userProfile });
            const [skillInput, setSkillInput] = useState('');

            const handleNext = () => {
                if (step < 5) setStep(step + 1);
                else {
                    setUserProfile(formData);
                    setCurrentRoute('dashboard');
                }
            };

            const addSkill = () => {
                if (!skillInput.trim()) return;
                if (!formData.skills.includes(skillInput.trim())) {
                    setFormData({ ...formData, skills: [...formData.skills, skillInput.trim()] });
                }
                setSkillInput('');
            };

            const removeSkill = (sk) => {
                setFormData({ ...formData, skills: formData.skills.filter(s => s !== sk) });
            };

            return (
                <div className="max-w-2xl mx-auto w-full my-8 p-6 bg-[#11131A] border border-[#232838] rounded-2xl space-y-6">
                    <div className="flex items-center justify-between border-b border-[#232838] pb-4">
                        <div>
                            <h2 className="text-xl font-bold text-[#F7F7F4]">Candidate Onboarding</h2>
                            <p className="text-xs text-[#F7F7F4]/60">Step {step} of 5: {
                                step === 1 ? 'Personal Details' :
                                step === 2 ? 'Academic Credentials' :
                                step === 3 ? 'Skills & Competencies' :
                                step === 4 ? 'Projects & Portfolio' : 'Target Career Goals'
                            }</p>
                        </div>
                        <span className="text-xs font-mono px-2 py-1 bg-[#232838] text-[#B8F34A] rounded">
                            {step * 20}% Completed
                        </span>
                    </div>

                    {step === 1 && (
                        <div className="space-y-4">
                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Full Name</label>
                                <input 
                                    type="text" 
                                    value={formData.name} 
                                    onChange={e => setFormData({ ...formData, name: e.target.value })}
                                    className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                />
                            </div>
                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Email</label>
                                <input 
                                    type="email" 
                                    value={formData.email} 
                                    onChange={e => setFormData({ ...formData, email: e.target.value })}
                                    className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                />
                            </div>
                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Location</label>
                                <input 
                                    type="text" 
                                    value={formData.location} 
                                    onChange={e => setFormData({ ...formData, location: e.target.value })}
                                    className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                />
                            </div>
                        </div>
                    )}

                    {step === 2 && (
                        <div className="space-y-4">
                            <div className="grid grid-cols-2 gap-3">
                                <div>
                                    <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Degree</label>
                                    <input 
                                        type="text" 
                                        value={formData.education.degree} 
                                        onChange={e => setFormData({ ...formData, education: { ...formData.education, degree: e.target.value } })}
                                        className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                    />
                                </div>
                                <div>
                                    <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Branch</label>
                                    <input 
                                        type="text" 
                                        value={formData.education.branch} 
                                        onChange={e => setFormData({ ...formData, education: { ...formData.education, branch: e.target.value } })}
                                        className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                    />
                                </div>
                            </div>
                            <div className="grid grid-cols-2 gap-3">
                                <div>
                                    <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">CGPA</label>
                                    <input 
                                        type="number" 
                                        step="0.1"
                                        value={formData.education.cgpa} 
                                        onChange={e => setFormData({ ...formData, education: { ...formData.education, cgpa: parseFloat(e.target.value) || 0 } })}
                                        className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                    />
                                </div>
                                <div>
                                    <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Graduation Year</label>
                                    <input 
                                        type="number" 
                                        value={formData.education.graduationYear} 
                                        onChange={e => setFormData({ ...formData, education: { ...formData.education, graduationYear: parseInt(e.target.value) || 2025 } })}
                                        className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                    />
                                </div>
                            </div>
                        </div>
                    )}

                    {step === 3 && (
                        <div className="space-y-4">
                            <div className="flex gap-2">
                                <input 
                                    type="text" 
                                    value={skillInput}
                                    onChange={e => setSkillInput(e.target.value)}
                                    placeholder="Add a technical skill (e.g., Python, Docker)"
                                    className="flex-1 px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                />
                                <button onClick={addSkill} className="px-4 py-2 bg-[#FF9F1C] text-black font-semibold text-xs rounded-xl">Add</button>
                            </div>
                            <div className="flex flex-wrap gap-2 pt-2">
                                {formData.skills.map(sk => (
                                    <span key={sk} className="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-[#232838] text-xs text-[#F7F7F4]">
                                        {sk}
                                        <button onClick={() => removeSkill(sk)} className="text-[#FF3D81] hover:text-white">✕</button>
                                    </span>
                                ))}
                            </div>
                        </div>
                    )}

                    {step === 4 && (
                        <div className="space-y-4">
                            <p className="text-xs text-[#F7F7F4]/60">Key Projects ({formData.projects.length} Listed)</p>
                            {formData.projects.map((proj, i) => (
                                <div key={i} className="p-3 bg-[#08090D] border border-[#232838] rounded-xl space-y-1">
                                    <div className="text-sm font-semibold text-[#F7F7F4]">{proj.name}</div>
                                    <div className="text-xs text-[#F7F7F4]/60">{proj.description}</div>
                                    <div className="text-[10px] font-mono text-[#B8F34A]">{proj.technologies}</div>
                                </div>
                            ))}
                        </div>
                    )}

                    {step === 5 && (
                        <div className="space-y-4">
                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Target Primary Role</label>
                                <select 
                                    value={formData.preferences.targetRole}
                                    onChange={e => setFormData({ ...formData, preferences: { ...formData.preferences, targetRole: e.target.value } })}
                                    className="w-full px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-sm"
                                >
                                    <option value="AI/ML Engineer">AI/ML Engineer</option>
                                    <option value="Machine Learning Engineer">Machine Learning Engineer</option>
                                    <option value="Data Scientist">Data Scientist</option>
                                    <option value="Software Engineer">Software Engineer</option>
                                    <option value="Full Stack Developer">Full Stack Developer</option>
                                    <option value="Backend Developer">Backend Developer</option>
                                </select>
                            </div>
                        </div>
                    )}

                    <div className="flex justify-between border-t border-[#232838] pt-4">
                        <button 
                            disabled={step === 1}
                            onClick={() => setStep(step - 1)}
                            className="px-4 py-2 text-xs rounded-xl border border-[#232838] text-[#F7F7F4]/60 disabled:opacity-40"
                        >
                            Previous
                        </button>
                        <button 
                            onClick={handleNext}
                            className="px-6 py-2 text-xs rounded-xl bg-[#8B5CF6] text-white font-semibold"
                        >
                            {step === 5 ? 'Save & Finish' : 'Next Step'}
                        </button>
                    </div>
                </div>
            );
        }

        function DashboardView({ userProfile, readinessScore, setCurrentRoute, setSelectedJobId, applications }) {
            const matches = useMemo(() => {
                return DEMO_JOBS.map(job => ({
                    job,
                    eligibility: calculateEligibility(userProfile, job)
                })).sort((a, b) => b.eligibility.matchPercentage - a.eligibility.matchPercentage);
            }, [userProfile]);

            const eligibleCount = matches.filter(m => m.eligibility.status === 'ELIGIBLE').length;

            return (
                <div className="space-y-6">
                    {/* Welcome Header */}
                    <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-[#11131A] p-6 rounded-2xl border border-[#232838]">
                        <div>
                            <h1 className="text-xl font-bold text-[#F7F7F4]">Welcome back, {userProfile.name} 👋</h1>
                            <p className="text-xs text-[#F7F7F4]/60 mt-1">Targeting: <span className="text-[#FF9F1C] font-semibold">{userProfile.preferences.targetRole}</span> • {userProfile.education.degree} ({userProfile.education.branch})</p>
                        </div>
                        <div className="flex items-center gap-3">
                            <div className="text-right">
                                <div className="text-[10px] text-[#F7F7F4]/50 uppercase tracking-wider">Career Readiness Score</div>
                                <div className="text-2xl font-extrabold text-[#B8F34A]">{readinessScore}/100</div>
                            </div>
                        </div>
                    </div>

                    {/* Stats Grid */}
                    <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
                        <div className="bg-[#11131A] p-4 rounded-xl border border-[#232838] space-y-1">
                            <div className="text-xs text-[#F7F7F4]/60">Resume ATS Rating</div>
                            <div className="text-2xl font-bold text-[#FF9F1C]">{userProfile.resumeScore || 82}%</div>
                            <div className="text-[10px] text-[#B8F34A]">✓ High keyword density</div>
                        </div>
                        <div className="bg-[#11131A] p-4 rounded-xl border border-[#232838] space-y-1">
                            <div className="text-xs text-[#F7F7F4]/60">Total Job Matches</div>
                            <div className="text-2xl font-bold text-[#FF3D81]">{matches.length} Roles</div>
                            <div className="text-[10px] text-[#F7F7F4]/50">Screened against 25 jobs</div>
                        </div>
                        <div className="bg-[#11131A] p-4 rounded-xl border border-[#232838] space-y-1">
                            <div className="text-xs text-[#F7F7F4]/60">Directly Eligible</div>
                            <div className="text-2xl font-bold text-[#B8F34A]">{eligibleCount} Roles</div>
                            <div className="text-[10px] text-[#B8F34A]">100% Academic Fit</div>
                        </div>
                        <div className="bg-[#11131A] p-4 rounded-xl border border-[#232838] space-y-1">
                            <div className="text-xs text-[#F7F7F4]/60">Active Applications</div>
                            <div className="text-2xl font-bold text-[#8B5CF6]">{applications.length} Saved/Applied</div>
                            <div className="text-[10px] text-[#8B5CF6]">Tracked in Kanban</div>
                        </div>
                    </div>

                    {/* Top Job Recommendations */}
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                        <div className="flex items-center justify-between">
                            <h2 className="font-bold text-base text-[#F7F7F4]">Top AI-Recommended Job Fits</h2>
                            <button onClick={() => setCurrentRoute('job-matcher')} className="text-xs text-[#FF9F1C] hover:underline">View All 25 Jobs →</button>
                        </div>

                        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                            {matches.slice(0, 4).map(({ job, eligibility }) => (
                                <div key={job.id} className="bg-[#08090D] p-4 rounded-xl border border-[#232838] space-y-3 flex flex-col justify-between">
                                    <div>
                                        <div className="flex items-start justify-between gap-2">
                                            <div>
                                                <h3 className="font-semibold text-sm text-[#F7F7F4]">{job.title}</h3>
                                                <p className="text-xs text-[#F7F7F4]/60">{job.company} • {job.location}</p>
                                            </div>
                                            <span className={`text-[10px] font-bold px-2 py-0.5 rounded-full ${
                                                eligibility.status === 'ELIGIBLE' ? 'bg-[#B8F34A]/20 text-[#B8F34A]' : 'bg-[#FF9F1C]/20 text-[#FF9F1C]'
                                            }`}>
                                                {eligibility.matchPercentage}% MATCH
                                            </span>
                                        </div>
                                        <p className="text-xs text-[#F7F7F4]/70 mt-2 line-clamp-2">{job.description}</p>
                                    </div>

                                    <div className="flex items-center justify-between pt-2 border-t border-[#232838]/50">
                                        <span className="text-xs font-mono text-[#B8F34A]">{job.salaryRange}</span>
                                        <button 
                                            onClick={() => { setSelectedJobId(job.id); setCurrentRoute('job-detail'); }}
                                            className="px-3 py-1.5 rounded-lg bg-[#232838] text-xs text-[#F7F7F4] hover:bg-[#8B5CF6] transition"
                                        >
                                            Inspect Eligibility
                                        </button>
                                    </div>
                                </div>
                            ))}
                        </div>
                    </div>
                </div>
            );
        }

        function JobMatcherView({ userProfile, setSelectedJobId, setCurrentRoute, applications, setApplications }) {
            const [filterStatus, setFilterStatus] = useState('ALL');
            const [searchTerm, setSearchTerm] = useState('');

            const evaluatedJobs = useMemo(() => {
                return DEMO_JOBS.map(job => ({
                    job,
                    eligibility: calculateEligibility(userProfile, job)
                })).filter(({ job, eligibility }) => {
                    const matchesSearch = job.title.toLowerCase().includes(searchTerm.toLowerCase()) || 
                                          job.company.toLowerCase().includes(searchTerm.toLowerCase()) ||
                                          job.requiredSkills.some(s => s.toLowerCase().includes(searchTerm.toLowerCase()));
                    if (!matchesSearch) return false;
                    if (filterStatus === 'ALL') return true;
                    return eligibility.status === filterStatus;
                }).sort((a, b) => b.eligibility.matchPercentage - a.eligibility.matchPercentage);
            }, [userProfile, filterStatus, searchTerm]);

            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div>
                                <h1 className="text-xl font-bold text-[#F7F7F4]">Job Matcher & Search</h1>
                                <p className="text-xs text-[#F7F7F4]/60">Evaluated deterministically against candidate's profile ({userProfile.education.branch}, CGPA {userProfile.education.cgpa})</p>
                            </div>
                        </div>

                        {/* Search & Status Filters */}
                        <div className="flex flex-col sm:flex-row gap-3">
                            <input 
                                type="text"
                                value={searchTerm}
                                onChange={e => setSearchTerm(e.target.value)}
                                placeholder="Search by role, company or skill (e.g., Python, Remote)..."
                                className="flex-1 px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-xs text-[#F7F7F4] focus:outline-none focus:border-[#8B5CF6]"
                            />
                            <div className="flex gap-2">
                                {['ALL', 'ELIGIBLE', 'ALMOST_ELIGIBLE', 'NOT_ELIGIBLE'].map(st => (
                                    <button 
                                        key={st}
                                        onClick={() => setFilterStatus(st)}
                                        className={`px-3 py-2 rounded-xl text-xs font-semibold transition ${
                                            filterStatus === st 
                                                ? 'bg-[#8B5CF6] text-white' 
                                                : 'bg-[#08090D] border border-[#232838] text-[#F7F7F4]/60 hover:text-white'
                                        }`}
                                    >
                                        {st === 'ALL' ? 'All (25)' : st.replace('_', ' ')}
                                    </button>
                                ))}
                            </div>
                        </div>
                    </div>

                    {/* Job List */}
                    <div className="space-y-4">
                        {evaluatedJobs.map(({ job, eligibility }) => (
                            <div key={job.id} className="bg-[#11131A] border border-[#232838] p-5 rounded-2xl flex flex-col md:flex-row md:items-center justify-between gap-4 hover:border-[#8B5CF6]/40 transition">
                                <div className="space-y-2 flex-1">
                                    <div className="flex flex-wrap items-center gap-2">
                                        <h3 className="font-bold text-base text-[#F7F7F4]">{job.title}</h3>
                                        <span className={`text-[10px] font-bold px-2 py-0.5 rounded-full ${
                                            eligibility.status === 'ELIGIBLE' ? 'bg-[#B8F34A]/20 text-[#B8F34A]' :
                                            eligibility.status === 'ALMOST_ELIGIBLE' ? 'bg-[#FF9F1C]/20 text-[#FF9F1C]' :
                                            'bg-[#FF3D81]/20 text-[#FF3D81]'
                                        }`}>
                                            {eligibility.status} ({eligibility.matchPercentage}%)
                                        </span>
                                    </div>
                                    <p className="text-xs text-[#F7F7F4]/60">{job.company} • {job.location} • Min CGPA: {job.minimumCGPA}</p>
                                    <div className="flex flex-wrap gap-1.5 pt-1">
                                        {job.requiredSkills.map(sk => (
                                            <span key={sk} className="text-[10px] px-2 py-0.5 rounded bg-[#08090D] border border-[#232838] text-[#F7F7F4]/80">
                                                {sk}
                                            </span>
                                        ))}
                                    </div>
                                </div>

                                <div className="flex items-center gap-3">
                                    <span className="text-xs font-mono text-[#B8F34A]">{job.salaryRange}</span>
                                    <button 
                                        onClick={() => { setSelectedJobId(job.id); setCurrentRoute('job-detail'); }}
                                        className="px-4 py-2 rounded-xl bg-gradient-to-r from-[#FF9F1C] to-[#FF3D81] text-white font-semibold text-xs shadow-glow-orange hover:opacity-90 transition"
                                    >
                                        Detailed Eligibility
                                    </button>
                                </div>
                            </div>
                        ))}
                    </div>
                </div>
            );
        }

        function JobDetailView({ jobId, userProfile, setCurrentRoute, applications, setApplications }) {
            const job = DEMO_JOBS.find(j => j.id === jobId) || DEMO_JOBS[0];
            const eligibility = calculateEligibility(userProfile, job);

            const isAlreadyTracked = applications.some(a => a.jobTitle === job.title);

            const handleTrackJob = () => {
                if (!isAlreadyTracked) {
                    setApplications([
                        ...applications,
                        { id: `app-${Date.now()}`, jobTitle: job.title, company: job.company, status: 'Applied', dateApplied: new Date().toISOString().split('T')[0], notes: 'Added from job matcher' }
                    ]);
                }
            };

            return (
                <div className="space-y-6">
                    <button onClick={() => setCurrentRoute('job-matcher')} className="text-xs text-[#FF9F1C] hover:underline flex items-center gap-1">
                        ← Back to Job Matcher
                    </button>

                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-6">
                        <div className="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-[#232838] pb-6">
                            <div>
                                <h1 className="text-2xl font-bold text-[#F7F7F4]">{job.title}</h1>
                                <p className="text-xs text-[#F7F7F4]/60 mt-1">{job.company} • {job.location} • {job.workMode}</p>
                            </div>
                            <div className="flex items-center gap-3">
                                <button 
                                    onClick={handleTrackJob}
                                    disabled={isAlreadyTracked}
                                    className="px-4 py-2 rounded-xl bg-[#8B5CF6] text-white font-semibold text-xs disabled:opacity-50"
                                >
                                    {isAlreadyTracked ? '✓ Added to Applications' : '+ Track Application'}
                                </button>
                            </div>
                        </div>

                        {/* Deterministic Evaluation Result Card */}
                        <div className="p-5 rounded-xl bg-[#08090D] border border-[#232838] space-y-3">
                            <div className="flex items-center justify-between">
                                <span className="text-xs font-mono text-[#F7F7F4]/50">DETERMINISTIC EVALUATION RESULT</span>
                                <span className="text-lg font-bold text-[#B8F34A]">{eligibility.matchPercentage}% FIT SCORE</span>
                            </div>
                            <p className="text-xs text-[#F7F7F4]/80 leading-relaxed">{eligibility.explanation}</p>

                            <div className="grid grid-cols-1 md:grid-cols-2 gap-4 pt-2">
                                <div>
                                    <div className="text-[10px] text-[#B8F34A] uppercase font-bold mb-1">Matched Criteria</div>
                                    <ul className="text-xs text-[#F7F7F4]/70 space-y-1">
                                        {eligibility.matchedRequirements.map((m, i) => <li key={i}>✓ {m}</li>)}
                                        {eligibility.matchedSkills.map((s, i) => <li key={i} className="text-[#B8F34A]">✓ Skill match: {s}</li>)}
                                    </ul>
                                </div>
                                <div>
                                    <div className="text-[10px] text-[#FF3D81] uppercase font-bold mb-1">Deficits / Gaps</div>
                                    <ul className="text-xs text-[#F7F7F4]/70 space-y-1">
                                        {eligibility.failedRequirements.map((f, i) => <li key={i} className="text-[#FF3D81]">✕ {f}</li>)}
                                        {eligibility.missingSkills.map((s, i) => <li key={i}>✕ Missing skill: {s}</li>)}
                                    </ul>
                                </div>
                            </div>
                        </div>

                        {/* Job Description */}
                        <div className="space-y-3">
                            <h3 className="font-semibold text-sm text-[#F7F7F4]">Role Description & Requirements</h3>
                            <p className="text-xs text-[#F7F7F4]/70 leading-relaxed">{job.description}</p>
                        </div>
                    </div>
                </div>
            );
        }

        function ResumeAnalyzerView({ userProfile, setUserProfile }) {
            const [analyzing, setAnalyzing] = useState(false);
            const [analysisResult, setAnalysisResult] = useState(null);

            const runAnalysis = () => {
                setAnalyzing(true);
                setTimeout(() => {
                    setAnalysisResult({
                        atsScore: 84,
                        detectedSkills: userProfile.skills,
                        strengths: [
                            "Strong representation of core technical terms (Python, SQL, Machine Learning)",
                            "Clear education credentials from accredited engineering institute",
                            "Includes actionable GitHub links and live URLs"
                        ],
                        weaknesses: [
                            "Lacks quantifiable metrics in internship experience (e.g. % performance increase)",
                            "Missing key cloud infrastructure tools (Docker, AWS) for senior AI roles"
                        ],
                        recommendations: [
                            "Add measurable impact statements to projects (e.g. Reduced model inference latency by 25%)",
                            "Include a dedicated section for Cloud / MLOps competencies"
                        ]
                    });
                    setAnalyzing(false);
                }, 1200);
            };

            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                        <h1 className="text-xl font-bold text-[#F7F7F4]">Resume Intelligence & ATS Analysis</h1>
                        <p className="text-xs text-[#F7F7F4]/60">Upload your resume PDF/DOCX or analyze current profile details instantly</p>

                        <div className="border-2 border-dashed border-[#232838] hover:border-[#8B5CF6] p-8 rounded-2xl text-center space-y-3 bg-[#08090D]/50 transition">
                            <Icon name="upload" className="w-8 h-8 text-[#8B5CF6] mx-auto" />
                            <div>
                                <p className="text-xs font-semibold text-[#F7F7F4]">Current Resume: {userProfile.resumeFileName || 'Alex_Sharma_Resume.pdf'}</p>
                                <p className="text-[10px] text-[#F7F7F4]/50">PDF or DOCX up to 10MB</p>
                            </div>
                            <button 
                                onClick={runAnalysis}
                                disabled={analyzing}
                                className="px-6 py-2.5 rounded-xl bg-[#8B5CF6] text-white font-semibold text-xs shadow-glow-purple disabled:opacity-50"
                            >
                                {analyzing ? 'Analyzing Keywords & Structure...' : 'Run AI Resume Intelligence Audit'}
                            </button>
                        </div>
                    </div>

                    {analysisResult && (
                        <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-6">
                            <div className="flex items-center justify-between border-b border-[#232838] pb-4">
                                <div>
                                    <h2 className="text-lg font-bold text-[#F7F7F4]">Audit Results</h2>
                                    <p className="text-xs text-[#F7F7F4]/50">AI-assisted structural and keyword estimate</p>
                                </div>
                                <div className="text-right">
                                    <span className="text-2xl font-extrabold text-[#B8F34A]">{analysisResult.atsScore}/100</span>
                                    <div className="text-[10px] text-[#F7F7F4]/50">Estimated ATS Compatibility</div>
                                </div>
                            </div>

                            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                                <div className="p-4 bg-[#08090D] border border-[#232838] rounded-xl space-y-2">
                                    <span className="text-xs font-bold text-[#B8F34A] uppercase">Detected Strengths</span>
                                    <ul className="text-xs text-[#F7F7F4]/70 space-y-1">
                                        {analysisResult.strengths.map((s, i) => <li key={i}>✓ {s}</li>)}
                                    </ul>
                                </div>
                                <div className="p-4 bg-[#08090D] border border-[#232838] rounded-xl space-y-2">
                                    <span className="text-xs font-bold text-[#FF3D81] uppercase">Areas for Improvement</span>
                                    <ul className="text-xs text-[#F7F7F4]/70 space-y-1">
                                        {analysisResult.weaknesses.map((w, i) => <li key={i}>✕ {w}</li>)}
                                    </ul>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        }

        function SkillGapView({ userProfile, setCurrentRoute }) {
            const [selectedTarget, setSelectedTarget] = useState('AI/ML Engineer');

            const targetSkillsMap = {
                'AI/ML Engineer': ['Python', 'SQL', 'Machine Learning', 'PyTorch', 'Docker', 'FastAPI', 'MLOps', 'Transformers'],
                'Full Stack Developer': ['React', 'Node.js', 'TypeScript', 'SQL', 'PostgreSQL', 'Tailwind CSS', 'Docker', 'Next.js'],
                'Data Scientist': ['Python', 'SQL', 'Pandas', 'Data Analysis', 'Statistics', 'Tableau', 'Machine Learning', 'PowerBI'],
            };

            const requiredList = targetSkillsMap[selectedTarget] || targetSkillsMap['AI/ML Engineer'];
            const userSkillsLower = userProfile.skills.map(s => s.toLowerCase());

            const strong = requiredList.filter(s => userSkillsLower.includes(s.toLowerCase()));
            const missing = requiredList.filter(s => !userSkillsLower.includes(s.toLowerCase()));

            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div>
                                <h1 className="text-xl font-bold text-[#F7F7F4]">Skill Gap Analyzer</h1>
                                <p className="text-xs text-[#F7F7F4]/60">Benchmark your current skill vector against industry standard job specs</p>
                            </div>
                            <select 
                                value={selectedTarget}
                                onChange={e => setSelectedTarget(e.target.value)}
                                className="px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-xs text-[#F7F7F4]"
                            >
                                <option value="AI/ML Engineer">AI/ML Engineer</option>
                                <option value="Full Stack Developer">Full Stack Developer</option>
                                <option value="Data Scientist">Data Scientist</option>
                            </select>
                        </div>
                    </div>

                    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-3">
                            <h3 className="font-semibold text-sm text-[#B8F34A]">✓ Verified Skills ({strong.length})</h3>
                            <div className="flex flex-wrap gap-2">
                                {strong.map(s => (
                                    <span key={s} className="px-3 py-1.5 rounded-lg bg-[#B8F34A]/10 border border-[#B8F34A]/30 text-xs font-medium text-[#B8F34A]">
                                        {s}
                                    </span>
                                ))}
                            </div>
                        </div>

                        <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-3">
                            <h3 className="font-semibold text-sm text-[#FF3D81]">✕ Missing Target Skills ({missing.length})</h3>
                            <div className="flex flex-wrap gap-2">
                                {missing.map(s => (
                                    <span key={s} className="px-3 py-1.5 rounded-lg bg-[#FF3D81]/10 border border-[#FF3D81]/30 text-xs font-medium text-[#FF3D81]">
                                        {s}
                                    </span>
                                ))}
                            </div>
                        </div>
                    </div>
                </div>
            );
        }

        function CareerRoadmapView({ userProfile, roadmapProgress, setRoadmapProgress }) {
            const steps = [
                { id: 'step-1', title: 'Phase 1: Deepen Python & Algorithmic Foundations', desc: 'Master data structures, time complexity, and Object-Oriented design patterns.' },
                { id: 'step-2', title: 'Phase 2: Advanced Machine Learning & Neural Nets', desc: 'Implement XGBoost, PyTorch neural networks, and model evaluation metrics.' },
                { id: 'step-3', title: 'Phase 3: Containerization with Docker & Microservices', desc: 'Build containerized inference APIs with Docker and FastAPI.' },
                { id: 'step-4', title: 'Phase 4: MLOps & Cloud Deployment', desc: 'Deploy model endpoints to AWS/GCP and automate CI/CD pipeline tests.' },
                { id: 'step-5', title: 'Phase 5: Technical Mock Interviews & Portfolio Polish', desc: 'Complete 10 mock technical rounds on CareerPilot AI.' }
            ];

            const toggleStep = (id) => {
                setRoadmapProgress({ ...roadmapProgress, [id]: !roadmapProgress[id] });
            };

            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-2">
                        <h1 className="text-xl font-bold text-[#F7F7F4]">Career Readiness Roadmap</h1>
                        <p className="text-xs text-[#F7F7F4]/60">Personalized timeline for target role: <span className="text-[#FF9F1C] font-semibold">{userProfile.preferences.targetRole}</span></p>
                    </div>

                    <div className="space-y-4">
                        {steps.map((step, idx) => {
                            const completed = roadmapProgress[step.id];
                            return (
                                <div key={step.id} className={`p-5 rounded-2xl border transition ${
                                    completed ? 'bg-[#11131A]/60 border-[#B8F34A]/40' : 'bg-[#11131A] border-[#232838]'
                                }`}>
                                    <div className="flex items-start justify-between gap-4">
                                        <div className="space-y-1">
                                            <div className="flex items-center gap-2">
                                                <span className="text-xs font-mono text-[#8B5CF6]">STEP {idx + 1}</span>
                                                <h3 className={`font-semibold text-sm ${completed ? 'line-through text-[#F7F7F4]/50' : 'text-[#F7F7F4]'}`}>
                                                    {step.title}
                                                </h3>
                                            </div>
                                            <p className="text-xs text-[#F7F7F4]/60">{step.desc}</p>
                                        </div>
                                        <button 
                                            onClick={() => toggleStep(step.id)}
                                            className={`px-3 py-1.5 rounded-lg text-xs font-semibold transition ${
                                                completed ? 'bg-[#B8F34A] text-black' : 'border border-[#232838] text-[#F7F7F4]/60 hover:text-white'
                                            }`}
                                        >
                                            {completed ? '✓ Completed' : 'Mark Complete'}
                                        </button>
                                    </div>
                                </div>
                            );
                        })}
                    </div>
                </div>
            );
        }

        function AIInterviewerPage({ userProfile, setUserProfile }) {
            const [selectedType, setSelectedType] = useState('Technical');
            const [activeSession, setActiveSession] = useState(false);
            const [currentQIndex, setCurrentQIndex] = useState(0);
            const [answer, setAnswer] = useState('');
            const [evaluations, setEvaluations] = useState([]);

            const questions = [
                "Explain the difference between overfitting and underfitting in Machine Learning, and how do you mitigate both?",
                "How does the Transformer self-attention mechanism work mathematically compared to traditional RNNs?",
                "How would you design a high-throughput REST API using FastAPI and Docker to handle ML inference requests?"
            ];

            const startSession = () => {
                setActiveSession(true);
                setCurrentQIndex(0);
                setEvaluations([]);
            };

            const submitAnswer = () => {
                const score = Math.floor(Math.random() * 25) + 70; // 70-95
                const newEval = {
                    question: questions[currentQIndex],
                    userAnswer: answer,
                    score,
                    feedback: "Good conceptual coverage! Consider mentioning specific regularization techniques like Dropout and L2 regularization."
                };
                setEvaluations([...evaluations, newEval]);
                setAnswer('');

                if (currentQIndex + 1 < questions.length) {
                    setCurrentQIndex(currentQIndex + 1);
                } else {
                    setActiveSession(false);
                    setUserProfile({ ...userProfile, interviewScore: Math.round((userProfile.interviewScore + score) / 2) });
                }
            };

            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div>
                                <h1 className="text-xl font-bold text-[#F7F7F4]">AI Technical Interviewer</h1>
                                <p className="text-xs text-[#F7F7F4]/60">Simulate mock interview rounds with real-time scoring and feedback</p>
                            </div>
                            {!activeSession && (
                                <button 
                                    onClick={startSession}
                                    className="px-5 py-2.5 rounded-xl bg-gradient-to-r from-[#8B5CF6] to-[#FF3D81] text-white font-semibold text-xs shadow-glow-purple"
                                >
                                    Start Mock Interview
                                </button>
                            )}
                        </div>
                    </div>

                    {activeSession ? (
                        <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                            <div className="flex items-center justify-between border-b border-[#232838] pb-3">
                                <span className="text-xs font-mono text-[#FF9F1C]">QUESTION {currentQIndex + 1} OF {questions.length}</span>
                                <span className="text-xs text-[#F7F7F4]/50">{selectedType} Round</span>
                            </div>

                            <div className="p-4 bg-[#08090D] border border-[#232838] rounded-xl text-sm font-semibold text-[#F7F7F4]">
                                {questions[currentQIndex]}
                            </div>

                            <div>
                                <label className="text-xs font-medium text-[#F7F7F4]/80 block mb-1">Your Spoken or Written Answer</label>
                                <textarea 
                                    rows="4"
                                    value={answer}
                                    onChange={e => setAnswer(e.target.value)}
                                    placeholder="Type your structured response here..."
                                    className="w-full p-3 bg-[#08090D] border border-[#232838] rounded-xl text-xs text-[#F7F7F4] focus:outline-none focus:border-[#8B5CF6]"
                                />
                            </div>

                            <button 
                                onClick={submitAnswer}
                                disabled={!answer.trim()}
                                className="px-6 py-2.5 rounded-xl bg-[#B8F34A] text-black font-bold text-xs disabled:opacity-40"
                            >
                                Submit Answer for AI Evaluation
                            </button>
                        </div>
                    ) : (
                        evaluations.length > 0 && (
                            <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                                <h3 className="font-bold text-base text-[#F7F7F4]">Interview Session Summary</h3>
                                {evaluations.map((ev, i) => (
                                    <div key={i} className="p-4 bg-[#08090D] border border-[#232838] rounded-xl space-y-2">
                                        <div className="flex justify-between text-xs font-semibold">
                                            <span className="text-[#F7F7F4]">Q: {ev.question}</span>
                                            <span className="text-[#B8F34A] font-bold">{ev.score}/100</span>
                                        </div>
                                        <p className="text-xs text-[#F7F7F4]/60">Feedback: {ev.feedback}</p>
                                    </div>
                                ))}
                            </div>
                        )
                    )}
                </div>
            );
        }

        function ApplicationsView({ applications, setApplications }) {
            const statuses = ['Saved', 'Applied', 'Interview', 'Offer', 'Rejected'];

            const [newJobTitle, setNewJobTitle] = useState('');
            const [newCompany, setNewCompany] = useState('');

            const handleAddApp = (e) => {
                e.preventDefault();
                if (!newJobTitle.trim() || !newCompany.trim()) return;
                setApplications([
                    ...applications,
                    { id: `app-${Date.now()}`, jobTitle: newJobTitle, company: newCompany, status: 'Applied', dateApplied: new Date().toISOString().split('T')[0], notes: 'Manual entry' }
                ]);
                setNewJobTitle('');
                setNewCompany('');
            };

            const updateStatus = (id, newStatus) => {
                setApplications(applications.map(a => a.id === id ? { ...a, status: newStatus } : a));
            };

            const deleteApp = (id) => {
                setApplications(applications.filter(a => a.id !== id));
            };

            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-4">
                        <h1 className="text-xl font-bold text-[#F7F7F4]">Application Tracker</h1>
                        <p className="text-xs text-[#F7F7F4]/60">Manage application statuses, interview schedules, and saved roles</p>

                        <form onSubmit={handleAddApp} className="flex flex-col sm:flex-row gap-3 pt-2">
                            <input 
                                type="text"
                                placeholder="Job Title (e.g. AI Engineer)"
                                value={newJobTitle}
                                onChange={e => setNewJobTitle(e.target.value)}
                                className="flex-1 px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-xs"
                            />
                            <input 
                                type="text"
                                placeholder="Company Name"
                                value={newCompany}
                                onChange={e => setNewCompany(e.target.value)}
                                className="flex-1 px-3 py-2 bg-[#08090D] border border-[#232838] rounded-xl text-xs"
                            />
                            <button type="submit" className="px-4 py-2 bg-[#8B5CF6] text-white font-semibold text-xs rounded-xl">
                                + Add
                            </button>
                        </form>
                    </div>

                    {/* Kanban Columns */}
                    <div className="grid grid-cols-1 md:grid-cols-5 gap-4 overflow-x-auto">
                        {statuses.map(st => {
                            const list = applications.filter(a => a.status === st);
                            return (
                                <div key={st} className="bg-[#11131A] border border-[#232838] p-3 rounded-2xl space-y-3 min-w-[200px]">
                                    <div className="flex items-center justify-between pb-2 border-b border-[#232838]">
                                        <span className="text-xs font-bold text-[#F7F7F4]">{st}</span>
                                        <span className="text-[10px] px-2 py-0.5 rounded bg-[#232838] text-[#B8F34A]">{list.length}</span>
                                    </div>

                                    <div className="space-y-2">
                                        {list.map(app => (
                                            <div key={app.id} className="bg-[#08090D] p-3 rounded-xl border border-[#232838] space-y-2">
                                                <div className="text-xs font-semibold text-[#F7F7F4]">{app.jobTitle}</div>
                                                <div className="text-[10px] text-[#F7F7F4]/60">{app.company}</div>
                                                <div className="text-[10px] text-[#F7F7F4]/40">{app.dateApplied}</div>

                                                <div className="flex items-center justify-between pt-1">
                                                    <select 
                                                        value={app.status}
                                                        onChange={e => updateStatus(app.id, e.target.value)}
                                                        className="bg-[#232838] text-[10px] text-[#F7F7F4] rounded px-1.5 py-1"
                                                    >
                                                        {statuses.map(s => <option key={s} value={s}>{s}</option>)}
                                                    </select>
                                                    <button onClick={() => deleteApp(app.id)} className="text-[10px] text-[#FF3D81]">✕</button>
                                                </div>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            );
                        })}
                    </div>
                </div>
            );
        }

        function ProfileView({ userProfile, setUserProfile }) {
            return (
                <div className="space-y-6">
                    <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-6">
                        <div className="flex items-center justify-between border-b border-[#232838] pb-4">
                            <div>
                                <h1 className="text-xl font-bold text-[#F7F7F4]">{userProfile.name}</h1>
                                <p className="text-xs text-[#F7F7F4]/60">{userProfile.email} • {userProfile.location}</p>
                            </div>
                            <span className="px-3 py-1 rounded-full bg-[#B8F34A]/20 text-[#B8F34A] text-xs font-bold">
                                Profile 92% Complete
                            </span>
                        </div>

                        <div className="space-y-4">
                            <h3 className="font-semibold text-sm text-[#F7F7F4]">Academic Information</h3>
                            <div className="grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">
                                <div className="p-3 bg-[#08090D] border border-[#232838] rounded-xl">
                                    <div className="text-[#F7F7F4]/50">Degree</div>
                                    <div className="font-semibold text-[#F7F7F4] mt-1">{userProfile.education.degree}</div>
                                </div>
                                <div className="p-3 bg-[#08090D] border border-[#232838] rounded-xl">
                                    <div className="text-[#F7F7F4]/50">Branch</div>
                                    <div className="font-semibold text-[#F7F7F4] mt-1">{userProfile.education.branch}</div>
                                </div>
                                <div className="p-3 bg-[#08090D] border border-[#232838] rounded-xl">
                                    <div className="text-[#F7F7F4]/50">CGPA</div>
                                    <div className="font-semibold text-[#B8F34A] mt-1">{userProfile.education.cgpa}</div>
                                </div>
                                <div className="p-3 bg-[#08090D] border border-[#232838] rounded-xl">
                                    <div className="text-[#F7F7F4]/50">Graduation</div>
                                    <div className="font-semibold text-[#F7F7F4] mt-1">{userProfile.education.graduationYear}</div>
                                </div>
                            </div>
                        </div>

                        <div className="space-y-3">
                            <h3 className="font-semibold text-sm text-[#F7F7F4]">Skill Stack ({userProfile.skills.length})</h3>
                            <div className="flex flex-wrap gap-2">
                                {userProfile.skills.map(sk => (
                                    <span key={sk} className="px-3 py-1 rounded-lg bg-[#232838] text-xs text-[#F7F7F4]">
                                        {sk}
                                    </span>
                                ))}
                            </div>
                        </div>
                    </div>
                </div>
            );
        }

        function SettingsView({ handleLogout }) {
            return (
                <div className="bg-[#11131A] p-6 rounded-2xl border border-[#232838] space-y-6">
                    <h1 className="text-xl font-bold text-[#F7F7F4]">Settings & Environment</h1>
                    
                    <div className="p-4 bg-[#08090D] border border-[#232838] rounded-xl space-y-2">
                        <span className="text-xs font-bold text-[#FF9F1C]">DEMO MODE STATE</span>
                        <p className="text-xs text-[#F7F7F4]/60">Currently operating using in-memory state and localStorage. Supabase integration endpoints ready for production key configuration.</p>
                    </div>

                    <button 
                        onClick={handleLogout}
                        className="px-4 py-2 rounded-xl bg-[#FF3D81] text-white font-semibold text-xs"
                    >
                        Log Out of Session
                    </button>
                </div>
            );
        }

        function Footer({ setCurrentRoute }) {
            return (
                <footer className="border-t border-[#232838] bg-[#08090D] py-10 px-4 sm:px-6 lg:px-8 text-xs text-[#F7F7F4]/60 mt-auto">
                    <div className="max-w-7xl mx-auto flex flex-col md:flex-row justify-between gap-6">
                        <div className="space-y-2">
                            <div className="font-bold text-sm text-[#F7F7F4]">CareerPilot AI</div>
                            <p className="max-w-xs">AI-powered career guidance, deterministic eligibility evaluation, and interview simulation.</p>
                        </div>
                        <div className="flex gap-8">
                            <div className="space-y-1">
                                <div className="font-semibold text-[#F7F7F4]">Product</div>
                                <div><button onClick={() => setCurrentRoute('job-matcher')} className="hover:text-white">Job Matcher</button></div>
                                <div><button onClick={() => setCurrentRoute('resume-analyzer')} className="hover:text-white">Resume Intelligence</button></div>
                            </div>
                            <div className="space-y-1">
                                <div className="font-semibold text-[#F7F7F4]">Tools</div>
                                <div><button onClick={() => setCurrentRoute('skill-gap')} className="hover:text-white">Skill Gap</button></div>
                                <div><button onClick={() => setCurrentRoute('ai-interviewer')} className="hover:text-white">AI Interviewer</button></div>
                            </div>
                        </div>
                    </div>
                </footer>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>

<script id="careerpilot-ambient-scroll">
(function () {
  const root = document.documentElement;
  let ticking = false;

  function update() {
    const y = window.scrollY || 0;
    const max = Math.max(document.documentElement.scrollHeight - window.innerHeight, 1);
    const progress = Math.min(y / max, 1);

    root.style.setProperty('--cp-scroll-y', y + 'px');
    root.style.setProperty('--cp-scroll-progress', progress.toFixed(4));
    ticking = false;
  }

  function onScroll() {
    if (!ticking) {
      requestAnimationFrame(update);
      ticking = true;
    }
  }

  update();
  window.addEventListener('scroll', onScroll, { passive: true });
  window.addEventListener('resize', update, { passive: true });
})();
</script>

</body>
</html>
