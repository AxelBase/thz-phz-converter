<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar fixed-top">
    <nav class="container d-flex align-items-center justify-content-between py-2 px-4">
        
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="nav-logo" />
                <span class="brand-name">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="bmac-button d-flex align-items-center gap-2"
                    on:click={toggleDropdown}
                    aria-label="Support options"
                >
                    <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
                    </svg>
                    <span class="d-none d-md-inline">Buy me a Coffee</span>
                    <span class="d-md-none">Coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown" transition:fly={{ y: 10, duration: 250 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$3</span> One Coffee
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$5</span> Two Coffees
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$10</span> Three Coffees
                        </a>

                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
                            Custom Amount
                        </a>

                        <a 
                            href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
                            on:click={closeDropdown}
                            class="custom-amount"
                        >
                            Buy via Crypto (BTC)
                        </a>
                    </div>
                {/if}
            </div>
        </div>

        <ul class="nav-links d-none d-lg-flex align-items-center m-0 p-0">
            <li><a href="{base}/#home">Home</a></li>
            <li><a href="{base}/#about">About</a></li>
            <li><a href="{base}/#how-to-use">How to Use</a></li>
            <li><a href="{base}/#faq">FAQ</a></li>
            <li><a href="{base}/blog" class="blog-btn">Blog</a></li>
        </ul>
    </nav>
</header>

<main>
    <slot />
</main>

<footer class="custom-footer shadow-lg">
    <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center h-100 px-4">
        <div class="footer-brand-area">
            <p class="m-0 footer-text">
                &copy; {currentYear} <strong>AxelBase</strong> THz - PHz Converter
            </p>
        </div>
        <div class="d-flex gap-4 mt-3 mt-md-0">
            <a href="{base}/privacy" class="footer-link">Privacy</a>
            <a href="{base}/terms" class="footer-link">Terms</a>
        </div>
    </div>
</footer>

<style>
    /* Bubbly Transparent Navbar */
    .custom-navbar {
        background: rgba(30, 33, 61, 0.85); /* Semi-transparent cobalt */
        backdrop-filter: blur(10px);
        -webkit-backdrop-filter: blur(10px);
        height: 70px;
        display: flex;
        align-items: center;
        z-index: 1050;
        margin: 15px 20px; /* Floats the header */
        border-radius: 50px; /* Bubbly shape */
        border: 1px solid rgba(255, 255, 255, 0.1);
        transition: var(--transition-smooth);
    }

    /* Keep container full width within the pill */
    .custom-navbar nav {
        width: 100%;
    }

    .nav-logo { height: 35px; transition: var(--transition-smooth); }
    .brand-group:hover .nav-logo { transform: rotate(15deg) scale(1.1); }
    .brand-name {
        color: white;
        font-weight: 700;
        font-size: 1.4rem;
        margin-left: 8px;
    }

    /* Coffee Button */
    .bmac-button {
        background: rgba(255, 255, 255, 0.15);
        border: 1px solid rgba(255, 255, 255, 0.2);
        color: white;
        padding: 8px 20px;
        border-radius: 50px;
        font-weight: 600;
        font-size: 0.9rem;
        transition: var(--transition-smooth);
    }
    .bmac-button:hover {
        background: white;
        color: var(--cobalt-primary);
        transform: translateY(-2px);
    }

    /* Dropdown */
    .bmac-dropdown {
        position: absolute;
        top: 55px;
        left: 50%;
        transform: translateX(-50%);
        width: 240px;
        background: white;
        border-radius: 20px;
        box-shadow: 0 15px 35px rgba(0,0,0,0.2);
        overflow: hidden;
        border: 1px solid rgba(0,0,0,0.05);
        z-index: 1000;
    }

    .bmac-dropdown a {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 12px 20px;
        color: #333;
        text-decoration: none;
        font-size: 0.95rem;
        font-weight: 600;
        transition: all 0.2s ease;
    }

    .bmac-dropdown a:hover {
        background: #f0f2ff;
        color: var(--cobalt-primary);
        padding-left: 28px;
    }

    .bmac-dropdown .amount {
        font-weight: 800;
        color: #5c67ff;
        font-size: 1.1rem;
    }

    .bmac-dropdown .custom-amount {
        border-top: 1px solid #eee;
        justify-content: center !important;
        font-size: 0.85rem;
        color: #666;
    }

    /* Nav Links */
    .nav-links { list-style: none; gap: 25px; }
    .nav-links a {
        color: rgba(255, 255, 255, 0.8);
        text-decoration: none;
        font-weight: 500;
        font-size: 0.95rem;
        transition: var(--transition-smooth);
    }
    .nav-links a:hover { color: white; }
    .blog-btn {
        background: var(--cobalt-accent);
        padding: 6px 20px;
        border-radius: 50px;
        color: white !important;
    }
    .blog-btn:hover { background: #5c67ff !important; }

    /* Improved Bubbly Relative Footer */
    .custom-footer {
        position: relative;
        margin: 40px 20px 20px 20px; /* Space from content and edges */
        padding: 20px 0;
        background: rgba(30, 33, 61, 0.95);
        backdrop-filter: blur(10px);
        -webkit-backdrop-filter: blur(10px);
        border-radius: 30px; /* Bubbly shape */
        border: 1px solid rgba(255, 255, 255, 0.08);
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    }

    /* Subtle inner glow for the footer */
    .custom-footer::before {
        content: "";
        position: absolute;
        top: 0; left: 0; right: 0; bottom: 0;
        border-radius: 30px;
        pointer-events: none;
        box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.1);
    }

    .footer-text { 
        color: rgba(255, 255, 255, 0.6);
        font-size: 0.9rem;
        letter-spacing: 0.3px;
        transition: color 0.3s ease;
    }

    .footer-brand-area:hover .footer-text {
        color: rgba(255, 255, 255, 0.9);
    }

    .footer-link {
        color: rgba(255, 255, 255, 0.8);
        text-decoration: none;
        font-weight: 500;
        font-size: 0.85rem;
        padding: 6px 12px;
        border-radius: 12px;
        background: rgba(255, 255, 255, 0.03);
        transition: all 0.3s ease;
    }

    .footer-link:hover { 
        background: rgba(255, 255, 255, 0.1);
        color: white;
        transform: translateY(-1px);
    }

    /* Responsive adjustments */
    @media (max-width: 768px) {
        .custom-navbar {
            margin: 10px;
            height: 60px;
        }
        .custom-footer {
            margin: 30px 10px 10px 10px;
            padding: 25px 0;
            text-align: center;
        }
    }
</style>