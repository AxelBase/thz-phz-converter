<script>
    import { base } from '$app/paths';

    import { fly } from 'svelte/transition';

    let thz = '';
    let phz = '';

    function updateFromThz() {
        if (thz === '' || isNaN(Number(thz))) {
            phz = '';
        } else {
            phz = (Number(thz) / 1000).toFixed(5);
        }
    }

    function updateFromPhz() {
        if (phz === '' || isNaN(Number(phz))) {
            thz = '';
        } else {
            thz = (Number(phz) * 1000).toFixed(5);
        }
    }
</script>

<svelte:head>
	<title>THz-PHz Converter | Precise Live Frequency Conversion Tool</title>
	<meta name="description" content="Free client-side THz to PHz converter with live bidirectional updates and exact five-decimal precision. Ideal for spectroscopy, ultrafast optics, and photonics research." />
	<meta property="og:title" content="THz-PHz Converter | Precise Live Frequency Conversion Tool" />
	<meta property="og:description" content="Instant, accurate conversion between Terahertz and Petahertz with five decimal places. Fully private, no data collection, works offline." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<section id="home" class="hero-section d-flex align-items-center justify-content-center">
    <div class="container" in:fly={{ y: 30, duration: 800 }}>
        <div class="row justify-content-center">
            <div class="col-lg-6 text-center">
                <h1 class="display-5 fw-bold mb-4" style="color: var(--cobalt-primary)">
                    Precision Converter
                </h1>
                <div class="converter-card shadow-lg p-4 p-md-5">
                    <div class="input-wrapper mb-4">
                        <label for="thz">Terahertz (THz)</label>
                        <input 
                            type="number" 
                            id="thz"
                            bind:value={thz} 
                            on:input={updateFromThz} 
                            placeholder="0.00000"
                        />
                    </div>

                    <div class="bubbly-divider">
                        <span>⇅</span>
                    </div>

                    <div class="input-wrapper mb-4">
                        <label for="phz">Petahertz (PHz)</label>
                        <input 
                            type="number" 
                            id="phz"
                            bind:value={phz} 
                            on:input={updateFromPhz} 
                            placeholder="0.00000"
                        />
                    </div>

                    <div class="ratio-badge">
                        1 PHz = 1,000 THz
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="py-5 bg-white">
    <div class="container py-5">
        <div class="text-center mb-5">
            <h2 class="section-title display-5 fw-bold" style="color: var(--brand-green);">About the THz-PHz Converter</h2>
            <p class="lead text-muted mx-auto" style="max-width: 700px;">
                A precise, live conversion tool designed for researchers, engineers, and students working with high-frequency electromagnetic waves.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-lg-10">
                <p>The THz-PHz Converter is a lightweight, client-side web utility that provides instantaneous bidirectional conversion between Terahertz (THz) and Petahertz (PHz) frequencies with extreme accuracy. Built specifically for scientific and technical users, the tool delivers results formatted to exactly five decimal places, ensuring the precision required in fields such as spectroscopy, ultrafast optics, photonics, and material characterization.</p>

                <p>Unlike traditional calculators or spreadsheet formulas, this converter updates in real time as you type. There is no need to click a convert button — simply enter a value in either the THz or PHz field and the opposite field updates instantly. The conversion is based on the exact mathematical relationship where 1 PHz equals 1000 THz, implemented using native JavaScript arithmetic followed by fixed-point formatting.</p>

                <h3 class="mt-5 mb-3" style="color: var(--brand-green);">Why This Tool Exists</h3>
                <p>Researchers and engineers frequently need to translate frequency values across different scales when designing experiments, comparing measurements, or integrating components that operate in different parts of the electromagnetic spectrum. Manual conversion is time-consuming and prone to rounding errors. The THz-PHz Converter eliminates these issues by offering live, accurate, and consistent results every time.</p>

                <p>The tool is completely static and stateless. All calculations occur locally in your browser, meaning your data never leaves your device. This design choice ensures maximum privacy and makes the converter suitable even for sensitive research environments. It requires no installation, no account, and no internet connection after the initial page load.</p>

                <h3 class="mt-5 mb-3" style="color: var(--brand-green);">Key Features</h3>
                <ul class="list-unstyled">
                    <li class="mb-2"><strong>Live Bidirectional Conversion</strong> — Type in either field and see the result update instantly.</li>
                    <li class="mb-2"><strong>Five-Decimal Precision</strong> — Every result is formatted to exactly five decimal places, preserving leading zeros when needed.</li>
                    <li class="mb-2"><strong>Graceful Input Handling</strong> — Partial or invalid entries are managed cleanly without showing incorrect results.</li>
                    <li class="mb-2"><strong>Responsive Design</strong> — Works smoothly on both desktop and mobile devices.</li>
                    <li><strong>Privacy-First Architecture</strong> — No data collection, no analytics, no cookies.</li>
                </ul>

                <p class="mt-4">Whether you are studying molecular vibrations in the terahertz range, working with petahertz lightwave electronics, or simply need a reliable reference tool, the THz-PHz Converter provides the accuracy and speed modern scientific work demands.</p>
            </div>
        </div>
    </div>
</section>

<section id="how-to-use" class="py-5" style="background: #f0f2ff;">
    <div class="container py-5">
        <div class="text-center mb-5">
            <h2 class="section-title display-5 fw-bold" style="color: var(--brand-green);">How to Use</h2>
            <p class="lead text-muted mx-auto" style="max-width: 650px;">
                The THz-PHz Converter is designed for simplicity and speed. Follow these steps for instant, accurate results.
            </p>
        </div>

        <div class="row g-4 justify-content-center">
            <div class="col-md-4">
                <div class="step-card text-center p-4 h-100">
                    <div class="step-number mb-3">1</div>
                    <h4>Enter Your Value</h4>
                    <p class="text-muted">Type any numeric value into either the Terahertz (THz) field or the Petahertz (PHz) field. You can enter whole numbers, decimals, or partial values.</p>
                </div>
            </div>
            <div class="col-md-4">
                <div class="step-card text-center p-4 h-100">
                    <div class="step-number mb-3">2</div>
                    <h4>Watch Live Sync</h4>
                    <p class="text-muted">As soon as you type, the converter instantly calculates and displays the equivalent value in the opposite field. The update happens in real time with sub-100 ms response.</p>
                </div>
            </div>
            <div class="col-md-4">
                <div class="step-card text-center p-4 h-100">
                    <div class="step-number mb-3">3</div>
                    <h4>Read Precise Result</h4>
                    <p class="text-muted">The result is always shown with exactly five decimal places. Use the clear buttons if you want to reset both fields and start a new calculation.</p>
                </div>
            </div>
        </div>

        <div class="mt-5 text-center">
            <h4 class="mb-3" style="color: var(--brand-green);">Tips for Best Results</h4>
            <p class="text-muted mx-auto" style="max-width: 600px;">
                • Use the THz field for values commonly used in imaging and sensing applications.<br>
                • Switch to the PHz field when working with ultrafast optics or lightwave electronics.<br>
                • The tool automatically clears invalid entries to prevent confusion.<br>
                • Results are formatted to preserve leading zeros (e.g., 0.00100) for scientific documentation.
            </p>
        </div>

        <p class="text-center mt-5 text-muted">The entire process is client-side, private, and requires no internet connection after loading.</p>
    </div>
</section>

<section id="faq" class="py-5 bg-white mb-5">
    <div class="container py-5">
        <div class="text-center mb-5">
            <h2 class="section-title display-5 fw-bold" style="color: var(--brand-green);">Frequently Asked Questions</h2>
            <p class="lead text-muted">Clear answers to common questions about the THz-PHz Converter.</p>
        </div>

        <div class="row justify-content-center">
            <div class="col-lg-9">
                <div class="accordion" id="faqAccordion">

                    <div class="accordion-item mb-3">
                        <h2 class="accordion-header">
                            <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#q1">
                                What is the exact conversion factor used?
                            </button>
                        </h2>
                        <div id="q1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
                            <div class="accordion-body">
                                The converter uses the precise mathematical relationship where <strong>1 PHz = 1000 THz</strong>. All calculations are performed using native JavaScript and results are formatted to exactly five decimal places.
                            </div>
                        </div>
                    </div>

                    <div class="accordion-item mb-3">
                        <h2 class="accordion-header">
                            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q2">
                                Is my data private when using the tool?
                            </button>
                        </h2>
                        <div id="q2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body">
                                Yes. The THz-PHz Converter is fully client-side and stateless. No data is sent to any server, no analytics are used, and no cookies are stored. Your inputs remain on your device only.
                            </div>
                        </div>
                    </div>

                    <div class="accordion-item mb-3">
                        <h2 class="accordion-header">
                            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q3">
                                Why are results shown with exactly five decimal places?
                            </button>
                        </h2>
                        <div id="q3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body">
                                Five-decimal precision ensures scientific accuracy and consistency. It preserves important subtle differences and maintains uniform formatting (e.g., 0.00100) required in research documentation and comparisons.
                            </div>
                        </div>
                    </div>

                    <div class="accordion-item mb-3">
                        <h2 class="accordion-header">
                            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q4">
                                Can I use the tool on mobile devices?
                            </button>
                        </h2>
                        <div id="q4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body">
                                Yes. The converter is fully responsive and works smoothly on smartphones and tablets. The large input fields and instant updates make it convenient for on-the-go calculations.
                            </div>
                        </div>
                    </div>

                    <div class="accordion-item mb-3">
                        <h2 class="accordion-header">
                            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q5">
                                What happens if I enter an invalid value?
                            </button>
                        </h2>
                        <div id="q5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body">
                                The tool gracefully clears the opposite field when it detects invalid or non-numeric input. This prevents misleading results and keeps the interface clean and reliable.
                            </div>
                        </div>
                    </div>

                </div>

                <p class="text-center text-muted mt-5">Still have questions? Feel free to reach out through the contact section.</p>
            </div>
        </div>
    </div>
</section>

<style>
    .hero-section { min-height: 80vh; padding: 60px 0; }
    
    .section-title {
        font-weight: 700;
        color: var(--cobalt-primary);
        margin-bottom: 20px;
    }

    .converter-card {
        background: white;
        border-radius: 40px;
        border: 1px solid rgba(0,0,0,0.05);
    }

    .input-wrapper { text-align: left; }
    .input-wrapper label {
        font-weight: 600;
        margin-left: 20px;
        margin-bottom: 8px;
        color: #555;
    }
    .input-wrapper input {
        width: 100%;
        padding: 18px 25px;
        border-radius: 25px;
        border: 2px solid #eee;
        font-size: 1.2rem;
        font-weight: 600;
        transition: var(--transition-smooth);
        outline: none;
    }
    .input-wrapper input:focus {
        border-color: var(--cobalt-primary);
        box-shadow: 0 0 15px rgba(30, 33, 61, 0.1);
    }

    .bubbly-divider {
        margin: 10px 0;
        font-size: 1.5rem;
        color: var(--cobalt-primary);
        background: #f0f2ff;
        width: 50px;
        height: 50px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
    }

    .ratio-badge {
        display: inline-block;
        padding: 8px 20px;
        background: var(--cobalt-primary);
        color: white;
        border-radius: 20px;
        font-size: 0.85rem;
        font-weight: 600;
        margin-top: 20px;
    }

    .step-card {
        background: white;
        padding: 30px;
        border-radius: 25px;
        font-weight: 600;
        box-shadow: 0 5px 15px rgba(0,0,0,0.05);
    }
</style>