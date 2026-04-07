<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | THz-PHz Converter</title>
	<meta name="description" content="Learn how the THz-PHz Converter protects your privacy with a strict no-data-collection policy." />
	<meta property="og:title" content="Privacy Policy | THz-PHz Converter" />
	<meta property="og:description" content="Learn how the THz-PHz Converter protects your privacy with a strict no-data-collection policy." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
<div class="breadcrumbs">
    <a href="{base}/blog" class="breadcrumb-link">
        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" class="me-1"><path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        Blog
    </a>
    <span class="separator">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="m9 18 6-6-6-6"/></svg>
    </span>
    <p class="breadcrumb-current">Privacy Policy</p>
</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 07, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>THz-PHz Converter</strong>, a simple client-side web utility. This Privacy Policy explains our commitment to protecting your privacy. We operate on a strict <strong>privacy-first principle</strong>. Because the entire tool runs directly in your browser, <strong>we do not collect, store, or process any personal data or user input</strong>. All frequency conversions happen locally on your device.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>The THz-PHz Converter is designed to be completely stateless and privacy-respecting. We do not collect:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong>: Names, email addresses, or any other personal details.</li>
			<li><strong>Usage Data</strong>: IP addresses, browser fingerprints, device information, or location data.</li>
			<li><strong>Input Data</strong>: Any THz or PHz values you enter are processed only in your browser and never transmitted to our servers.</li>
			<li><strong>Analytics or Tracking Data</strong>: We do not use cookies, Google Analytics, tracking pixels, or any third-party monitoring tools.</li>
		</ul>
		<p>All calculations are performed using native JavaScript in your browser. Your data never leaves your device.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you use the THz-PHz Converter:</p>
		<ul>
			<li><strong>Live Conversion</strong>: Values entered in either the THz or PHz field are converted instantly using local JavaScript.</li>
			<li><strong>No Server Communication</strong>: No data is sent over the internet. The tool requires no backend and performs all operations client-side.</li>
			<li><strong>Temporary Session Only</strong>: Your input exists only while the page is open. Refreshing or closing the tab clears everything.</li>
		</ul>
		<p>This architecture ensures <strong>complete data isolation</strong> and makes the tool suitable even for sensitive scientific or research work.</p>

		<h2>4. Third-Party Services</h2>
		<p>We do not integrate any third-party services that collect data. The site uses Bootstrap via CDN for styling and standard SvelteKit static hosting. These services do not track individual users or access your conversion inputs.</p>

		<h2>5. Cookies and Tracking Technologies</h2>
		<p>The THz-PHz Converter <strong>does not use cookies</strong> or any tracking technologies. The entire application is stateless, meaning no persistent data is stored beyond your current browser session.</p>

		<h2>6. Data Security</h2>
		<p>Since we collect no data, there is nothing for us to secure on our side. We recommend that you:</p>
		<ul>
			<li>Use a modern, updated web browser.</li>
			<li>Avoid entering sensitive information in any online tool unless necessary.</li>
			<li>Clear your browser cache regularly for added privacy.</li>
		</ul>

		<h2>7. Children's Privacy</h2>
		<p>This tool is intended for general scientific and educational use and is not directed at children under 13. We do not knowingly collect any information from children.</p>

		<h2>8. International Users</h2>
		<p>Because no personal data is collected, the tool complies by default with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA</strong>, and similar laws worldwide.</p>

		<h2>9. Changes to This Privacy Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>10. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, please feel free to reach out via the contact information provided on the site.</p>

		<p class="italic-note">By using the THz-PHz Converter, you acknowledge and agree to this Privacy Policy. Your privacy and data security remain our top priority.</p>
	</article>
</div>

<style>
    .post-layout {
        max-width: 800px;
        padding-top: 2rem;
        padding-bottom: 4rem;
    }

    /* Bubbly Breadcrumbs */
    .breadcrumbs {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        margin-bottom: 2rem;
        font-size: 0.85rem;
        font-weight: 600;
    }

    .breadcrumb-link {
        display: flex;
        align-items: center;
        color: var(--cobalt-primary);
        text-decoration: none;
        background: rgba(92, 103, 255, 0.1); /* Light cobalt tint */
        padding: 6px 14px;
        border-radius: 50px;
        transition: all 0.3s ease;
    }

    .breadcrumb-link:hover {
        background: var(--cobalt-primary);
        color: white;
        transform: translateY(-1px);
        text-decoration: none;
    }

    .separator {
        color: #ccc;
        display: flex;
        align-items: center;
    }

    .breadcrumb-current {
        margin: 0;
        color: #888;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
        max-width: 300px; /* Prevents long titles from breaking layout */
    }

    /* Rest of your existing prose styles */
    .prose {
        line-height: 1.8;
    }
    .prose .post-meta {
        color: var(--text-secondary);
        font-size: 0.9rem;
        margin-bottom: 2rem;
        border-bottom: 1px solid #eee;
        padding-bottom: 1rem;
    }
    .prose h1, .prose h2 {
        color: var(--cobalt-primary); /* Updated to match your cobalt theme */
    }
    .prose h1 {
        font-size: 2.5rem;
        margin-bottom: 0.5rem;
    }
    .prose h2 {
        margin-top: 2.5rem;
        border-bottom: 1px solid #eee;
        padding-bottom: 0.5rem;
    }
    .prose p {
        color: #333;
    }
    .prose .italic-note {
        font-style: italic;
        color: var(--text-secondary);
        text-align: center;
        margin-top: 3rem;
    }

    /* Mobile tweak */
    @media (max-width: 576px) {
        .breadcrumb-current {
            max-width: 150px;
        }
    }
</style>