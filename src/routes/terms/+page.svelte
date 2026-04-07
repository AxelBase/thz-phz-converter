<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | THz-PHz Converter</title>
	<meta name="description" content="Read the Terms and Conditions for using the THz-PHz Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | THz-PHz Converter" />
	<meta property="og:description" content="Read the Terms and Conditions for using the THz-PHz Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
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
    <p class="breadcrumb-current">Terms and Conditions</p>
</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 07, 2026</p>

		<h2>1. Introduction</h2>
		<p>These Terms and Conditions govern your use of the <strong>THz-PHz Converter</strong>, a free client-side web utility for bidirectional frequency conversion between Terahertz (THz) and Petahertz (PHz). By accessing or using this tool, you agree to be bound by these terms. If you do not agree, please do not use the converter.</p>

		<h2>2. Description of Service</h2>
		<p>The THz-PHz Converter is a static, browser-based tool that performs live mathematical conversion between THz and PHz with five-decimal-place precision. All processing occurs locally in your browser. The tool is provided <strong>as is</strong> for educational, research, and general reference purposes.</p>

		<h2>3. Accuracy and Limitations</h2>
		<p>While we strive for high accuracy using standard JavaScript arithmetic and <strong>.toFixed(5)</strong> formatting, the tool is not intended for safety-critical or life-dependent applications. Results should be independently verified when used in professional or scientific work. We do not guarantee absolute precision beyond the limitations of floating-point arithmetic in web browsers.</p>

		<h2>4. Acceptable Use</h2>
		<p>You agree to use the THz-PHz Converter only for lawful purposes. You must not:</p>
		<ul>
			<li>Attempt to reverse-engineer, modify, or distribute the tool in ways that violate its open static nature.</li>
			<li>Use the tool in any manner that could overburden or disrupt the hosting infrastructure (though this is unlikely as it is fully static).</li>
		</ul>

		<h2>5. Intellectual Property</h2>
		<p>The design, layout, and code of the THz-PHz Converter are the property of the developer. You may use the tool freely for personal and professional purposes, but you may not claim ownership or remove attribution where applicable.</p>

		<h2>6. Disclaimer of Warranties</h2>
		<p>The tool is provided on an <strong>“as is” and “as available”</strong> basis without any warranties of any kind, either express or implied. We disclaim all warranties regarding accuracy, reliability, or fitness for any particular purpose.</p>

		<h2>7. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the THz-PHz Converter.</p>

		<h2>8. Changes to Terms</h2>
		<p>We reserve the right to update these Terms and Conditions at any time. Continued use of the tool after changes are posted constitutes your acceptance of the new terms.</p>

		<h2>9. Governing Law</h2>
		<p>These terms are governed by the laws of the jurisdiction where the site is hosted. Any disputes will be resolved in accordance with applicable local laws.</p>

		<h2>10. Contact Us</h2>
		<p>If you have questions about these Terms and Conditions, please contact us through the site.</p>

		<p class="italic-note">Thank you for using the THz-PHz Converter. We hope it serves as a reliable and accurate tool for your frequency conversion needs.</p>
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