html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Legacy Care Partners | Senior Living Investment Opportunity</title>
    <meta name="description" content="Legacy Care Partners is a scalable venture revolutionizing senior living in Northern Virginia. Discover our proptech model for high-return, social impact investment.">
    <meta name="keywords" content="senior living investment, assisted living virginia, proptech, social impact investing, real estate investment trust, Northern Virginia real estate">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Calm Professional (Warm neutrals with a subtle, trustworthy blue accent) -->
    <!-- Application Structure Plan: A thematic, single-page scrollable dashboard designed as a narrative for investors. A sticky navigation bar allows users to jump between key sections: The Opportunity, The Solution, Scalability, Financials, and The Ask. This structure guides the user from the high-level problem to the specific investment opportunity in a logical flow. -->
    <!-- Visualization & Content Choices: Market Opportunity -> Goal: Show the financial gap -> Viz: Bar Chart comparing ALF cost to senior income -> Interaction: Hover for details -> Justification: Clearly visualizes the target "middle market." | Solution -> Goal: Explain the process -> Viz: Interactive HTML timeline for the 70-day cycle -> Interaction: Click phases for details -> Justification: Breaks down a complex process into digestible, explorable steps. | Financials -> Goal: Present projections -> Viz: Grouped Bar Chart (Revenue/NOI) & Donut Chart (Use of Funds) -> Interaction: Hover for details -> Justification: Standard, investor-friendly visualizations for key financial data. All charts via Chart.js/Canvas. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F8F7F4;
            color: #1a202c;
        }
        .nav-link {
            transition: color 0.2s;
        }
        .nav-link:hover {
            color: #2563eb;
        }
        .kpi-card {
            background-color: #FFFFFF;
            border-left: 4px solid #2563eb;
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
        }
        .section-title {
            color: #1E293B;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            height: 320px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
        .timeline-item-content {
            display: none;
            transition: opacity 0.3s ease-in-out;
        }
        .timeline-item.active .timeline-item-content {
            display: block;
        }
        .timeline-item-button.active {
            background-color: #2563eb;
            color: white;
            border-color: #2563eb;
        }
        .blog-card {
            transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
        }
        .blog-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
        }
    </style>
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "Organization",
      "name": "Legacy Care Partners",
      "url": "https://www.legacycarepartners.invest",
      "logo": "https://placehold.co/200x60/1E293B/FFFFFF?text=LCP",
      "contactPoint": {
        "@type": "ContactPoint",
        "telephone": "+1-571-555-0100",
        "contactType": "Investor Relations"
      },
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "123 Innovation Drive",
        "addressLocality": "Reston",
        "addressRegion": "VA",
        "postalCode": "20190",
        "addressCountry": "US"
      },
      "sameAs": [
        "https://www.linkedin.com/company/legacy-care-partners-placeholder",
        "https://www.crunchbase.com/organization/legacy-care-partners-placeholder"
      ]
    }
    </script>
</head>
<body class="antialiased">

    <header class="bg-white/80 backdrop-blur-md shadow-sm sticky top-0 z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-xl font-bold text-gray-800">
                Legacy Care Partners
            </div>
            <div class="hidden md:flex space-x-8 items-center">
                <a href="#opportunity" class="text-gray-600 nav-link">Opportunity</a>
                <a href="#solution" class="text-gray-600 nav-link">Solution</a>
                <a href="#scalability" class="text-gray-600 nav-link">Scalability</a>
                <a href="#insights" class="text-gray-600 nav-link">Insights</a>
                <a href="#financials" class="text-gray-600 nav-link">Financials</a>
                <a href="#ask" class="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 transition">The Ask</a>
            </div>
        </nav>
    </header>

    <main>
        <section id="hero" class="py-20 md:py-32 bg-white">
            <div class="container mx-auto px-6 text-center">
                <h1 class="text-4xl md:text-6xl font-bold text-gray-800 leading-tight">Senior Living is Broken.</h1>
                <h2 class="text-4xl md:text-6xl font-bold text-blue-600 leading-tight mt-2">We're Rebuilding It, One Neighborhood at a Time.</h2>
                <p class="mt-6 text-lg md:text-xl text-gray-600 max-w-3xl mx-auto">Legacy Care Partners has developed a highly scalable, capital-efficient model to capture the multi-billion dollar senior living market by converting existing homes into nurse-managed care hubs.</p>
                <div class="mt-12 grid grid-cols-2 md:grid-cols-4 gap-6 max-w-5xl mx-auto">
                    <div class="kpi-card p-4 rounded-lg text-center">
                        <p class="text-3xl font-bold text-blue-600">$450B+</p>
                        <p class="text-gray-600">U.S. Senior Living Market</p>
                    </div>
                    <div class="kpi-card p-4 rounded-lg text-center">
                        <p class="text-3xl font-bold text-blue-600">90%</p>
                        <p class="text-gray-600">of Seniors Want to "Age in Place"</p>
                    </div>
                    <div class="kpi-card p-4 rounded-lg text-center">
                        <p class="text-3xl font-bold text-blue-600">70-Day</p>
                        <p class="text-gray-600">Standardized Conversion Cycle</p>
                    </div>
                    <div class="kpi-card p-4 rounded-lg text-center">
                        <p class="text-3xl font-bold text-blue-600">10 Homes</p>
                        <p class="text-gray-600">Targeted in First 6 Months</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="opportunity" class="py-20">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold section-title">The Opportunity: A Broken Market Ripe for Disruption</h2>
                    <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">The "middle market" represents millions of seniors whose primary asset, home equity, remains illiquid while they face the undesirable choice of leaving their communities for facilities they can't afford.</p>
                </div>
                <div class="bg-white p-6 md:p-8 rounded-lg shadow-lg">
                     <h3 class="text-xl font-semibold text-center text-gray-700 mb-2">The Senior Care Affordability Gap</h3>
                    <p class="text-sm text-gray-500 text-center mb-6">Traditional Assisted Living costs far exceed the typical income of middle-market seniors, creating a massive, underserved demographic.</p>
                    <div class="chart-container">
                        <canvas id="opportunityChart" role="img" aria-label="Bar chart showing that the typical senior's annual income of $35,000 is far less than the average annual cost of traditional assisted living, which is $84,000."></canvas>
                    </div>
                </div>
            </div>
        </section>

        <section id="solution" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold section-title">Our Solution: The Neighborhood Legacy Co-op</h2>
                     <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">Our capital-efficient model unlocks home equity to fund long-term care, transforming a residential real estate asset into a high-yield, recurring revenue engine.</p>
                </div>
                <div class="grid md:grid-cols-3 gap-8 text-center mb-16">
                    <div class="p-6">
                        <h3 class="text-3xl font-bold text-blue-600 mb-2">1. Pool Equity</h3>
                        <p class="text-gray-600">A small group of neighbors forms a legal co-op, leveraging their collective home equity to create a self-sustaining care fund.</p>
                    </div>
                    <div class="p-6">
                        <h3 class="text-3xl font-bold text-blue-600 mb-2">2. Convert Home</h3>
                        <p class="text-gray-600">Using our 70-day playbook, we renovate a single host home into a modern, accessible, and licensed residential care hub.</p>
                    </div>
                    <div class="p-6">
                        <h3 class="text-3xl font-bold text-blue-600 mb-2">3. Deliver Care</h3>
                        <p class="text-gray-600">Our management company is contracted to provide comprehensive, 24/7 nurse-managed care, paid for by the co-op's fund.</p>
                    </div>
                </div>
                <div class="max-w-4xl mx-auto mt-12">
                    <h3 class="text-xl font-semibold text-center text-gray-700 mb-8">The Standardized 70-Day Launch Cycle</h3>
                    <p class="text-sm text-gray-500 text-center mb-6">Our proprietary, repeatable process enables rapid, parallel launches. Click on a phase to see key activities.</p>
                    <div id="timeline" class="space-y-4">
                        <div class="timeline-item">
                            <button class="timeline-item-button w-full text-left p-4 border rounded-lg font-semibold transition flex justify-between items-center">
                                <span>Phase 1: Acquisition & Financing (Day 0-10)</span>
                                <span>▼</span>
                            </button>
                            <div class="timeline-item-content p-4 bg-gray-50 rounded-b-lg">
                                <ul class="list-disc list-inside text-gray-600">
                                    <li>Resident LLC is legally formed.</li>
                                    <li>Equity Conversion Fund is closed and capitalized.</li>
                                    <li>Host home is selected and inspection is completed.</li>
                                    <li>Management Conversion Fee is wired to LCP.</li>
                                </ul>
                            </div>
                        </div>
                        <div class="timeline-item">
                            <button class="timeline-item-button w-full text-left p-4 border rounded-lg font-semibold transition flex justify-between items-center">
                                <span>Phase 2: Design & Permitting (Day 10-20)</span>
                                <span>▼</span>
                            </button>
                            <div class="timeline-item-content p-4 bg-gray-50 rounded-b-lg">
                                <ul class="list-disc list-inside text-gray-600">
                                    <li>Architect/GC finalize the standardized retrofit plan.</li>
                                    <li>Permit applications are submitted using pre-approved templates.</li>
                                    <li>Bulk orders for furniture and supplies are placed.</li>
                                </ul>
                            </div>
                        </div>
                         <div class="timeline-item">
                            <button class="timeline-item-button w-full text-left p-4 border rounded-lg font-semibold transition flex justify-between items-center">
                                <span>Phase 3: Renovation & Fit-Out (Day 20-60)</span>
                                <span>▼</span>
                            </button>
                            <div class="timeline-item-content p-4 bg-gray-50 rounded-b-lg">
                                <ul class="list-disc list-inside text-gray-600">
                                    <li>Accessibility and safety upgrades are installed.</li>
                                    <li>Kitchen and bathroom modifications are completed.</li>
                                    <li>Furnishings are delivered and installed.</li>
                                </ul>
                            </div>
                        </div>
                         <div class="timeline-item">
                            <button class="timeline-item-button w-full text-left p-4 border rounded-lg font-semibold transition flex justify-between items-center">
                                <span>Phase 4: Operational Onboarding (Day 60-70)</span>
                                <span>▼</span>
                            </button>
                            <div class="timeline-item-content p-4 bg-gray-50 rounded-b-lg">
                                <ul class="list-disc list-inside text-gray-600">
                                    <li>Caregiver team is recruited and trained.</li>
                                    <li>Final licensing inspection is passed.</li>
                                    <li>Pharmacy, food, and other vendors are activated.</li>
                                    <li>Residents move in and operations begin.</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="scalability" class="py-20">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold section-title">Designed for Exponential Scale</h2>
                     <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">Our franchise-like playbook, vendor lock-in, and standardized processes allow for rapid, predictable expansion, targeting 10 operational homes in the first 6 months.</p>
                </div>
                 <div class="bg-white p-6 md:p-8 rounded-lg shadow-lg">
                     <h3 class="text-xl font-semibold text-center text-gray-700 mb-2">Projected Home Openings (First 6 Months)</h3>
                    <p class="text-sm text-gray-500 text-center mb-6">The model accelerates after an initial setup period, with multiple homes launching in parallel cohorts.</p>
                    <div class="chart-container">
                        <canvas id="scalabilityChart" role="img" aria-label="A line chart showing the cumulative number of homes becoming operational over a 6-month period, starting at 0 and ramping up to 10 by month 6."></canvas>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="insights" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold section-title">Industry Insights & Daily Briefing</h2>
                     <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">Demonstrating thought leadership on the trends shaping senior care, proptech, and healthcare investment.</p>
                </div>
                <div class="border-b pb-12 mb-12">
                    <h3 class="text-2xl font-bold text-center text-gray-700 mb-8">Our Strategic Analysis</h3>
                    <div class="grid md:grid-cols-3 gap-8">
                        <div class="bg-gray-50 p-6 rounded-lg shadow-sm">
                            <h4 class="font-bold text-lg text-blue-600">PropTech Meets the Silver Tsunami</h4>
                            <p class="mt-2 text-gray-600">An analysis of how technology-driven residential real estate models are uniquely positioned to solve the senior housing crisis. We explore the financial mechanics of our Equity Conversion Fund.</p>
                            <a href="#" class="mt-4 inline-block text-blue-600 font-semibold hover:underline">Read Analysis &rarr;</a>
                        </div>
                        <div class="bg-gray-50 p-6 rounded-lg shadow-sm">
                            <h4 class="font-bold text-lg text-blue-600">The Case for Hyper-Local Senior Care</h4>
                            <p class="mt-2 text-gray-600">Why small-scale, neighborhood-integrated care homes produce better health outcomes and higher resident satisfaction than large, institutional facilities. A look at the data on social connection.</p>
                             <a href="#" class="mt-4 inline-block text-blue-600 font-semibold hover:underline">Read Analysis &rarr;</a>
                        </div>
                        <div class="bg-gray-50 p-6 rounded-lg shadow-sm">
                            <h4 class="font-bold text-lg text-blue-600">Navigating Zoning in Northern Virginia</h4>
                            <p class="mt-2 text-gray-600">Our strategic approach to Virginia's group home and ALF regulations. An overview of how our standardized playbook de-risks the permitting and licensing process for investors.</p>
                             <a href="#" class="mt-4 inline-block text-blue-600 font-semibold hover:underline">Read Analysis &rarr;</a>
                        </div>
                    </div>
                </div>
                <div>
                     <h3 class="text-2xl font-bold text-center text-gray-700 mb-8">Daily Senior Care Briefing</h3>
                     <div class="grid md:grid-cols-3 gap-8">
                        <article class="bg-white rounded-lg shadow-lg overflow-hidden blog-card">
                            <img src="https://placehold.co/600x400/93c5fd/1E293B?text=Wellness" alt="Seniors participating in a yoga class." class="w-full h-48 object-cover">
                            <div class="p-6">
                                <span class="text-xs font-semibold text-blue-600 bg-blue-100 px-2 py-1 rounded-full">WELLNESS</span>
                                <h4 class="font-bold text-lg mt-2">Beyond Bingo: The Rise of Holistic Wellness in Modern Senior Living</h4>
                                <p class="mt-2 text-gray-600 text-sm">A look into how personalized nutrition, mental health support, and social engagement are becoming the new standard of care, leading to better outcomes.</p>
                                <p class="mt-4 text-xs text-gray-500">Source: The Sunrise Blog</p>
                            </div>
                        </article>
                        <article class="bg-white rounded-lg shadow-lg overflow-hidden blog-card">
                             <img src="https://placehold.co/600x400/60a5fa/1E293B?text=Research" alt="A chart showing positive data trends." class="w-full h-48 object-cover">
                            <div class="p-6">
                                <span class="text-xs font-semibold text-blue-600 bg-blue-100 px-2 py-1 rounded-full">DATA & RESEARCH</span>
                                <h4 class="font-bold text-lg mt-2">New IOA Study Links Social Integration to Longevity in Older Adults</h4>
                                <p class="mt-2 text-gray-600 text-sm">Data from a 5-year study confirms that seniors in small, community-integrated settings report higher life satisfaction and have lower rates of cognitive decline.</p>
                                <p class="mt-4 text-xs text-gray-500">Source: The Institute on Aging</p>
                            </div>
                        </article>
                        <article class="bg-white rounded-lg shadow-lg overflow-hidden blog-card">
                             <img src="https://placehold.co/600x400/3b82f6/FFFFFF?text=Policy" alt="An official looking document with a gavel." class="w-full h-48 object-cover">
                            <div class="p-6">
                                <span class="text-xs font-semibold text-blue-600 bg-blue-100 px-2 py-1 rounded-full">HEALTHCARE POLICY</span>
                                <h4 class="font-bold text-lg mt-2">Navigating the Maze: 2026 Medicare Advantage Changes and Their Impact</h4>
                                <p class="mt-2 text-gray-600 text-sm">Key policy shifts in Medicare Advantage plans will affect senior care choices. We analyze the opportunities for innovative residential care models to fill the gaps.</p>
                                <p class="mt-4 text-xs text-gray-500">Source: Medicare Daily News</p>
                            </div>
                        </article>
                     </div>
                </div>
            </div>
        </section>

        <section id="financials" class="py-20">
            <div class="container mx-auto px-6">
                 <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold section-title">Compelling Financials & Strong Returns</h2>
                     <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">The model demonstrates strong operating leverage with high profit margins and a clear path to significant profitability as we scale.</p>
                </div>
                <div class="grid lg:grid-cols-2 gap-8">
                    <div class="bg-white p-6 md:p-8 rounded-lg shadow-lg">
                        <h3 class="text-xl font-semibold text-center text-gray-700 mb-2">3-Year Financial Projections</h3>
                        <p class="text-sm text-gray-500 text-center mb-6">Revenue and Net Operating Income show substantial growth year-over-year.</p>
                        <div class="chart-container">
                            <canvas id="financialsChart" role="img" aria-label="A grouped bar chart displaying financial projections for years 1, 2, and 3. It shows Total Revenue growing from $390k to $1.11M and Net Operating Income growing from $307k to $782k."></canvas>
                        </div>
                    </div>
                    <div class="bg-white p-6 md:p-8 rounded-lg shadow-lg">
                        <h3 class="text-xl font-semibold text-center text-gray-700 mb-2">Use of Seed Capital ($580k)</h3>
                        <p class="text-sm text-gray-500 text-center mb-6">Funds will be strategically deployed to establish the infrastructure for rapid scaling.</p>
                        <div class="chart-container">
                            <canvas id="useOfFundsChart" role="img" aria-label="A donut chart detailing the use of the $580k seed capital. Allocations are: Vendor Retainers 34.5%, PMO Salaries 25.9%, Operating Reserve 17.2%, Legal & Licensing 13.8%, and Marketing 8.6%."></canvas>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="ask" class="py-20 bg-gray-800 text-white">
            <div class="container mx-auto px-6 text-center">
                <h2 class="text-3xl md:text-4xl font-bold">The Ask</h2>
                <p class="mt-6 text-5xl md:text-6xl font-bold text-blue-400">$580,000</p>
                <p class="mt-4 text-lg max-w-2xl mx-auto">We are seeking seed capital to achieve our first major milestone of 10 operational homes. This investment provides a unique first-mover advantage in a market poised for fundamental change.</p>
                <button class="mt-8 bg-blue-600 text-white font-bold px-8 py-4 rounded-lg text-lg hover:bg-blue-700 transition shadow-lg">Request Business Plan & Contact Us</button>
            </div>
        </section>
    </main>

    <footer class="bg-slate-900 text-white py-12">
        <div class="container mx-auto px-6 text-center">
             <h3 class="text-lg font-semibold">Legacy Care Partners</h3>
             <p class="max-w-md mx-auto mt-2 text-sm text-gray-400">Revolutionizing senior living through community, dignity, and smart investment.</p>
             <div class="mt-6">
                 <p class="text-sm text-gray-300">123 Innovation Drive, Reston, VA 20190</p>
                 <p class="text-sm text-gray-300">invest@legacycarepartners.invest | (571) 555-0100</p>
             </div>
             <div class="mt-6 flex justify-center space-x-6">
                 <a href="#" class="text-gray-400 hover:text-white">LinkedIn</a>
                 <a href="#" class="text-gray-400 hover:text-white">Crunchbase</a>
             </div>
            <p class="text-xs text-gray-500 mt-8">&copy; 2025 Legacy Care Partners. All Rights Reserved.</p>
            <p class="text-xs text-gray-500 mt-2">This is a conceptual presentation for investment purposes and does not constitute an offer to sell securities.</p>
        </div>
    </footer>
    
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const opportunityData = {
                labels: ['Typical Senior Income', 'Traditional Assisted Living'],
                datasets: [{
                    label: 'Annual Cost / Income',
                    data: [35000, 84000],
                    backgroundColor: ['#60a5fa', '#ef4444'],
                    borderColor: ['#2563eb', '#b91c1c'],
                    borderWidth: 1
                }]
            };

            const opportunityConfig = {
                type: 'bar',
                data: opportunityData,
                options: {
                    maintainAspectRatio: false,
                    indexAxis: 'y',
                    scales: {
                        x: {
                            beginAtZero: true,
                            ticks: {
                                callback: function(value) {
                                    return '$' + value.toLocaleString();
                                }
                            }
                        }
                    },
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.dataset.label + ': $' + context.parsed.x.toLocaleString();
                                }
                            }
                        }
                    }
                }
            };
            new Chart(document.getElementById('opportunityChart'), opportunityConfig);

            const scalabilityData = {
                labels: ['Month 1', 'Month 2', 'Month 3', 'Month 4', 'Month 5', 'Month 6'],
                datasets: [{
                    label: 'Cumulative Homes Operational',
                    data: [0, 0, 3, 3, 5, 10],
                    fill: true,
                    borderColor: '#2563eb',
                    backgroundColor: 'rgba(37, 99, 235, 0.1)',
                    tension: 0.3
                }]
            };
            
            const scalabilityConfig = {
                type: 'line',
                data: scalabilityData,
                options: {
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: {
                                display: true,
                                text: 'Number of Homes'
                            },
                            ticks: {
                                stepSize: 1
                            }
                        }
                    },
                    plugins: {
                        legend: { display: false }
                    }
                }
            };
            new Chart(document.getElementById('scalabilityChart'), scalabilityConfig);
            
            const financialsData = {
                labels: ['Year 1', 'Year 2', 'Year 3'],
                datasets: [
                    {
                        label: 'Total Revenue',
                        data: [390000, 750000, 1110000],
                        backgroundColor: '#60a5fa',
                    },
                    {
                        label: 'Net Operating Income',
                        data: [307000, 484500, 782000],
                        backgroundColor: '#2563eb',
                    }
                ]
            };
            
            const financialsConfig = {
                type: 'bar',
                data: financialsData,
                options: {
                    maintainAspectRatio: false,
                    scales: {
                         y: {
                            beginAtZero: true,
                            ticks: {
                                callback: function(value) {
                                    return '$' + (value / 1000) + 'k';
                                }
                            }
                        }
                    },
                    plugins: {
                        legend: { position: 'top' },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.dataset.label + ': $' + context.parsed.y.toLocaleString();
                                }
                            }
                        }
                    }
                }
            };
            new Chart(document.getElementById('financialsChart'), financialsConfig);

            const useOfFundsData = {
                labels: ['PMO Salaries', 'Vendor Retainers', 'Legal & Licensing', 'Marketing', 'Operating Reserve'],
                datasets: [{
                    data: [150000, 200000, 80000, 50000, 100000],
                    backgroundColor: ['#1d4ed8', '#2563eb', '#3b82f6', '#60a5fa', '#93c5fd'],
                    hoverOffset: 4
                }]
            };
            
            const useOfFundsConfig = {
                type: 'doughnut',
                data: useOfFundsData,
                options: {
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'bottom' },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.label || '';
                                    let value = context.parsed;
                                    let sum = context.dataset.data.reduce((a, b) => a + b, 0);
                                    let percentage = ((value / sum) * 100).toFixed(1) + '%';
                                    return `${label}: $${value.toLocaleString()} (${percentage})`;
                                }
                            }
                        }
                    }
                }
            };
            new Chart(document.getElementById('useOfFundsChart'), useOfFundsConfig);

            const timelineItems = document.querySelectorAll('.timeline-item');
            timelineItems.forEach(item => {
                const button = item.querySelector('.timeline-item-button');
                button.addEventListener('click', () => {
                    const wasActive = item.classList.contains('active');
                    timelineItems.forEach(i => {
                        i.classList.remove('active');
                        i.querySelector('.timeline-item-button').classList.remove('active');
                    });
                    if (!wasActive) {
                        item.classList.add('active');
                        button.classList.add('active');
                    }
                });
            });
        });
    </script>
</body>
</html>

