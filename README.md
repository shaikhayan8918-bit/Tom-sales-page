# Tom-sales-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Ultimate Jet Guide - Earn $100K+ as a Private Jet Broker</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            overflow-x: hidden;
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
        }

        .container {
            width: 100%;
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .hero-section {
            background: linear-gradient(135deg, #1a1a1a 0%, #2c2c2c 100%);
            color: white;
            padding: 40px 0;
            text-align: center;
        }

        .preheader {
            background: #ff6b35;
            color: white;
            padding: 10px 0;
            font-weight: bold;
            font-size: 0.9em;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .hero h1 {
            font-size: 2.5em;
            font-weight: bold;
            margin: 30px 0 20px;
            line-height: 1.2;
        }

        .hero h2 {
            font-size: 1.3em;
            margin-bottom: 30px;
            color: #f0f0f0;
            font-weight: normal;
        }

        .vsl-container {
            margin: 30px 0;
            position: relative;
            display: inline-block;
        }

        .vsl-icon {
            width: 300px;
            height: 170px;
            background: linear-gradient(45deg, #333, #555);
            border-radius: 15px;
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
            border: 3px solid #ff6b35;
            overflow: hidden;
        }

        .vsl-icon:hover {
            transform: scale(1.05);
        }

        .play-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 60px;
            height: 60px;
            background: #ff6b35;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            color: white;
        }

        .play-button::after {
            content: "▶";
            margin-left: 3px;
        }

        .vsl-text {
            margin-top: 15px;
            font-weight: bold;
            color: #ff6b35;
            font-size: 1.1em;
        }

        .primary-cta {
            background: #ff6b35;
            color: white;
            padding: 18px 40px;
            font-size: 1.2em;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin: 30px 0;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s ease;
        }

        .primary-cta:hover {
            background: #e55a2b;
            transform: translateY(-2px);
        }

        .section {
            padding: 60px 0;
            width: 100%;
            max-width: 800px;
            margin: 0 auto;
        }

        .section h2 {
            font-size: 2.2em;
            margin-bottom: 30px;
            text-align: center;
            color: #1a1a1a;
            line-height: 1.3;
        }

        .section h3 {
            font-size: 1.8em;
            margin: 40px 0 20px;
            color: #2c2c2c;
        }

        .section p {
            font-size: 1.1em;
            margin-bottom: 20px;
            color: #444;
        }

        .highlight {
            background: #fff3e0;
            padding: 30px;
            border-left: 5px solid #ff6b35;
            margin: 30px 0;
            border-radius: 5px;
        }

        .testimonial {
            background: #f8f8f8;
            padding: 30px;
            border-radius: 10px;
            margin: 30px 0;
            font-style: italic;
            border-left: 4px solid #ff6b35;
        }

        .bullets {
            list-style: none;
            margin: 30px 0;
        }

        .bullets li {
            padding: 15px 0;
            border-bottom: 1px solid #eee;
            font-size: 1.1em;
        }

        .bullets li:before {
            content: "✈";
            color: #ff6b35;
            font-weight: bold;
            margin-right: 15px;
            font-size: 1.2em;
        }

        .offer-box {
            background: linear-gradient(135deg, #1a1a1a 0%, #2c2c2c 100%);
            color: white;
            padding: 50px 30px;
            text-align: center;
            border-radius: 15px;
            margin: 50px 0;
        }

        .offer-box h2 {
            color: white;
            margin-bottom: 30px;
        }

        .price {
            font-size: 2em;
            color: #ff6b35;
            font-weight: bold;
            margin: 20px 0;
        }

        .guarantee {
            background: #e8f5e8;
            padding: 25px;
            border-radius: 10px;
            margin: 30px 0;
            text-align: center;
            border: 2px solid #4CAF50;
        }

        .faq {
            background: #f9f9f9;
            padding: 50px 0;
        }

        .faq-item {
            margin-bottom: 30px;
            padding: 25px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .faq-question {
            font-weight: bold;
            font-size: 1.2em;
            color: #1a1a1a;
            margin-bottom: 15px;
        }

        .urgency {
            background: #ff6b35;
            color: white;
            padding: 20px;
            text-align: center;
            font-weight: bold;
            margin: 30px 0;
            border-radius: 8px;
        }

        @media (max-width: 768px) {
            .hero h1 {
                font-size: 1.8em;
            }
            
            .hero h2 {
                font-size: 1.1em;
            }
            
            .vsl-icon {
                width: 250px;
                height: 140px;
            }
            
            .section h2 {
                font-size: 1.8em;
            }
            
            .container {
                padding: 0 15px;
            }
            
            .section {
                padding: 40px 0;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 1.5em;
            }
            
            .vsl-icon {
                width: 220px;
                height: 120px;
            }
            
            .primary-cta {
                padding: 15px 25px;
                font-size: 1em;
            }
        }
    </style>
</head>
<body>
    <!-- Preheader -->
    <div class="preheader">
        <div class="container">
            ATTENTION: Ambitious Individuals Ready to Break Into High-Paying Aviation
        </div>
    </div>

    <!-- Hero Section -->
    <div class="hero-section">
        <div class="container">
            <div class="hero">
                <h1>Earn $100,000+ Per Year as a <strong>Private Jet Broker</strong> in Just 6-9 Months</h1>
                <h2>Even if you know NOTHING about aviation and have never sold a single jet before</h2>
                
                <div class="vsl-container">
                    <a href="https://docs.google.com/document/d/1uIemFmdTV6fgmv-XK3XVlHjZU7IjnTRY8lYLF37eg5E/edit?usp=sharing" target="_blank" style="text-decoration: none; color: inherit;">
                        <div class="vsl-icon">
                            <div class="play-button"></div>
                        </div>
                        <div class="vsl-text">Click Here To See The: VSL I WROTE FOR YOU</div>
                    </a>
                </div>
                
                <button class="primary-cta" onclick="scrollToOffer()">GET INSTANT ACCESS TO THE JET LIFE ACADEMY</button>
            </div>
        </div>
    </div>

    <!-- Problem Identification -->
    <div class="section">
        <div class="container">
            <h2>You're Trapped in a Dead-End Job While Millionaires Are Flying Right Over Your Head</h2>
            
            <p>Every single day, you watch the clock...</p>
            
            <p>Counting down the minutes until you can escape your cubicle prison.</p>
            
            <p>While you're stuck making someone else rich for $50,000 a year...</p>
            
            <p>Private jets are taking off and landing just miles from your house, carrying deals worth <strong>MILLIONS</strong>.</p>
            
            <p>You've tried real estate. The market crashed and burned your savings.</p>
            
            <p>You've tried affiliate marketing. Made $73 last month. Wow.</p>
            
            <p>You've even looked into starting your own business... but everything requires massive upfront investment or years of experience you don't have.</p>
            
            <div class="highlight">
                <p><strong>Here's the brutal truth:</strong> While you're spinning your wheels in another "opportunity" that promises the world and delivers pennies...</p>
                
                <p>A select group of people are making $100,000+ per year in an industry so profitable that a SINGLE deal can pay more than most people make in six months.</p>
            </div>
            
            <p>But here's what really stings...</p>
            
            <p>You're not even aware this industry exists.</p>
            
            <p>And the people making these massive commissions? Most of them started with zero aviation experience too.</p>
        </div>
    </div>

    <!-- Origin Story -->
    <div class="section">
        <div class="container">
            <h2>How a Broke Car Salesman Cracked the $10 Million Private Jet Code</h2>
            
            <p>Three years ago, I was exactly where you are right now.</p>
            
            <p>Grinding 60-hour weeks selling used cars for a boss who treated me like dirt...</p>
            
            <p>Making barely enough to cover rent, let alone build any kind of future.</p>
            
            <p>Then one afternoon, a guy in a $3,000 suit walked onto the lot...</p>
            
            <p>Instead of looking at cars, he asked me a question that changed everything:</p>
            
            <p><em>"Kid, you're wasting your talent on $30,000 cars. Why aren't you selling $3 million jets?"</em></p>
            
            <p>I laughed. Told him I didn't know the first thing about planes.</p>
            
            <p>That's when he dropped the bombshell...</p>
            
            <div class="highlight">
                <p><strong>"The private jet industry is desperate for salespeople. The old guard is retiring, and there's nobody to replace them. With your sales skills and the right training, you could make more in one jet deal than you make in two years selling cars."</strong></p>
            </div>
            
            <p>Six months later, I closed my first jet deal.</p>
            
            <p>Commission: <strong>$47,000</strong>.</p>
            
            <p>From a single sale.</p>
            
            <p>The problem with every other "opportunity" you've tried?</p>
            
            <p>They're all fighting over scraps in oversaturated markets...</p>
            
            <p>While private aviation remains this hidden goldmine that 99% of people don't even know exists.</p>
        </div>
    </div>

    <!-- Solution Revelation -->
    <div class="section">
        <div class="container">
            <h2>Introducing The "Jet Life Model" - The Only System That Turns Complete Aviation Rookies Into Six-Figure Jet Brokers</h2>
            
            <p>Here's what makes this different from every other sales opportunity...</p>
            
            <p>Most sales jobs require you to fight 50 other reps for the same tired leads.</p>
            
            <p>In private aviation, there are literally <strong>more jets than qualified brokers</strong>.</p>
            
            <p>While real estate agents are begging for $200,000 house listings...</p>
            
            <p>Jet owners are desperately searching for someone - anyone - who can professionally represent their $2 million aircraft.</p>
            
            <div class="highlight">
                <p><strong>The Jet Life Model works on a simple principle:</strong> Find jet owners who need to sell, match them with buyers who need to buy, collect massive commissions in between.</p>
            </div>
            
            <h3>Here's the math that'll blow your mind:</h3>
            
            <ul class="bullets">
                <li><strong>Traditional sales:</strong> Sell 200 cars at $500 commission = $100,000 (and your soul)</li>
                <li><strong>Jet Life Model:</strong> Sell 4 jets at $25,000 commission = $100,000 (and your dignity intact)</li>
            </ul>
            
            <p>But here's the kicker...</p>
            
            <p>Most people assume you need decades of aviation experience.</p>
            
            <p><strong>Dead wrong.</strong></p>
            
            <p>My highest-earning student sold her first jet 3 months after completing our training...</p>
            
            <p>Her background? Customer service at a cell phone store.</p>
            
            <p>The secret isn't aviation expertise...</p>
            
            <p>It's knowing exactly what jet owners want to hear, when they want to hear it, and how to position yourself as the solution to their biggest problem.</p>
        </div>
    </div>

    <!-- Product Introduction -->
    <div class="section">
        <div class="container">
            <h2>The Ultimate Jet Guide: Your Fast-Track Entry Into Aviation's Most Lucrative Career</h2>
            
            <p>After helping 200+ complete beginners build six-figure jet brokerage businesses...</p>
            
            <p>I've distilled everything into a bulletproof system that eliminates all the guesswork.</p>
            
            <p>No more wondering "what do I say to a millionaire?"</p>
            
            <p>No more fear about sounding like an amateur.</p>
            
            <p>No more anxiety about whether you're "qualified enough."</p>
            
            <div class="highlight">
                <p><strong>The Ultimate Jet Guide gives you everything you need to confidently walk into this industry and start generating serious income within your first 90 days.</strong></p>
            </div>
            
            <h3>Here's what separates this from every other training program:</h3>
            
            <ul class="bullets">
                <li><strong>2-Day Intensive Boot Camp:</strong> Learn customer psychology, objection handling, and market analysis that turns skeptical millionaires into eager clients</li>
                <li><strong>The Numbers Game Blueprint:</strong> Exact formula for turning 10,000 calls into your first $50,000 commission (most people quit after 100 calls - big mistake)</li>
                <li><strong>Escalating Commission Structure:</strong> Start at standard rates, but unlock higher splits as you prove yourself (our top earners keep 80% of every deal)</li>
                <li><strong>Millionaire Mindset Decoder:</strong> Understand exactly how ultra-wealthy buyers think so you can speak their language from day one</li>
                <li><strong>Deal Flow Mastery:</strong> Never run out of potential listings with our proprietary lead generation system</li>
            </ul>
            
            <p>But here's what really sets this apart...</p>
            
            <p>Most training programs teach you skills and send you on your way.</p>
            
            <p>We give you ongoing mentorship, deal support, and access to our private broker network...</p>
            
            <p>Because your success is literally our business model.</p>
        </div>
    </div>

    <!-- Offer Structure -->
    <div class="offer-box">
        <div class="container">
            <h2>Your Complete Jet Life Academy Package</h2>
            
            <ul class="bullets" style="text-align: left; color: white;">
                <li><strong>2-Day In-Person Aviation Mastery Bootcamp:</strong> Walk out knowing more about jets than 90% of wannabe brokers</li>
                <li><strong>The Millionaire Psychology Playbook:</strong> Scripts and strategies for engaging ultra-high-net-worth individuals</li>
                <li><strong>Lead Generation War Room:</strong> Ongoing access to deal flow and listing opportunities</li>
                <li><strong>Monthly Coaching Calls:</strong> Direct access to active brokers closing million-dollar deals</li>
                <li><strong>Commission Escalation Program:</strong> Earn higher percentages as you hit performance milestones</li>
                <li><strong>Broker Network Access:</strong> Connect with established professionals for mentorship and deal sharing</li>
            </ul>
            
            <div class="guarantee">
                <h3 style="color: #4CAF50; margin-bottom: 15px;">Our Iron-Clad Success Guarantee</h3>
                <p style="color: #333;">Follow our system exactly as taught. Make your 10,000 calls. Put in the work for 6 months. If you don't secure at least one listing that could generate $10,000+ in commission, we'll refund every penny of your training investment.</p>
            </div>
            
            <div class="urgency">
                <p><strong>CRITICAL NOTICE:</strong> We only accept 25 new students per quarter to ensure quality training and mentorship. Current class is 78% full.</p>
            </div>
            
            <button class="primary-cta" onclick="scrollToApplication()" style="font-size: 1.1em; padding: 20px 50px;">SECURE YOUR SPOT IN THE NEXT JET LIFE ACADEMY</button>
        </div>
    </div>

    <!-- FAQ Section -->
    <div class="faq">
        <div class="container">
            <h2>The Questions Everyone Asks (And Why They're Missing the Point)</h2>
            
            <div class="faq-item">
                <div class="faq-question">Q: "I don't know anything about jets. How can I possibly compete with experienced brokers?"</div>
                <p>This is actually your biggest advantage. Experienced brokers are stuck in old-school thinking. They assume all buyers want the same thing. You'll learn our fresh approach that's closing deals the "experts" can't touch. Plus, our training eliminates the 5-year learning curve in just 2 days.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "Making 10,000 calls sounds overwhelming. Is there an easier way?"</div>
                <p>Everyone wants the easy way. That's why 95% of people stay broke. Those 10,000 calls are your competitive moat - most people won't do it, which means more deals for you. Plus, we give you the exact scripts that turn cold calls into warm relationships.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What if I invest the money and don't make any sales?"</div>
                <p>Fair question. Here's the thing - we're so confident in our system that we guarantee your first listing opportunity. But more importantly, the skills you learn here transfer to any high-ticket sales role. Worst case? You become a better salesperson. Best case? You build a million-dollar brokerage.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "Why would millionaires trust someone with no aviation background?"</div>
                <p>Millionaires don't care about your aviation expertise - they care about your ability to solve their problems. When a jet owner needs to sell quickly, they want someone hungry and responsive, not someone who talks about engine specs for an hour. We teach you exactly what matters to buyers and sellers.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "How long before I see my first commission?"</div>
                <p>Our fastest student made $28,000 in his second month. Our average student sees their first significant commission within 4-6 months. Remember - one deal can change your entire financial picture. This isn't about quick money, it's about building lasting wealth.</p>
            </div>
            
            <button class="primary-cta" onclick="scrollToApplication()" style="margin-top: 40px;">STOP MAKING EXCUSES - RESERVE YOUR ACADEMY SPOT</button>
        </div>
    </div>

    <script>
        function scrollToOffer() {
            document.querySelector('.offer-box').scrollIntoView({behavior: 'smooth'});
        }
        
        function scrollToApplication() {
            // This would scroll to an application form if one existed
            alert('Application form would appear here - contact for enrollment details');
        }
    </script>
</body>
</html>
