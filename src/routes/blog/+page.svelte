<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Why Precise THz to PHz Conversion Matters in Modern Science', 
      description: 'Explore the importance of accurate frequency scaling when working across the terahertz and petahertz spectrum in spectroscopy, imaging, and ultrafast optics.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Understanding the THz-PHz Relationship: The Factor of 1000', 
      description: 'A detailed look at the mathematical foundation of the conversion (1 PHz = 1000 THz) and why fixed five-decimal precision is essential for reliable results.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Practical Applications of Terahertz Frequencies', 
      description: 'How THz waves enable non-invasive imaging, material characterization, security screening, and biomedical diagnostics.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Petahertz Regime: Frontiers in Ultrafast Electronics and Photonics', 
      description: 'Discover emerging uses of petahertz frequencies in lightwave electronics, high-speed optical processing, and next-generation communication systems.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Live Bidirectional Conversion: How the Tool Ensures Instant Accuracy', 
      description: 'Learn how real-time updates on every keystroke, combined with strict toFixed(5) formatting, deliver sub-100ms responsive and trustworthy conversions.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Handling Edge Cases: Partial Inputs and Invalid Numbers', 
      description: 'Technical insights into graceful degradation when inputs are empty or non-numeric, ensuring the converter always remains stable and user-friendly.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Real-World Examples: Converting Between THz and PHz', 
      description: 'Walk through practical calculation examples used in research, including spectroscopy setups, astronomical observations, and optical system design.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | THz-PHz Converter Insights</title>
  <meta name="description" content="In-depth articles on terahertz and petahertz frequencies, conversion techniques, scientific applications, and best practices for precise frequency calculations." />
</svelte:head>

<div class="container py-5 blog-index">
  <header class="blog-header text-center mb-5" in:fly={{ y: -20, duration: 600 }}>
    <h1 class="display-5 fw-bold mb-3" style="color: var(--cobalt-primary)">
      Scientific Insights
    </h1>
    <p class="subtitle lead text-muted mx-auto" style="max-width: 720px;">
      Technical articles exploring the science behind terahertz and petahertz frequencies, 
      precise conversion methods, and their applications in research and technology.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none shadow-sm">
          <div class="card-body d-flex flex-column p-4">
            <div class="category-tag">Scientific Theory</div>
            <h2 class="post-title h5 fw-bold">{post.title}</h2>
            <p class="post-description flex-grow-1">{post.description}</p>
            <div class="read-more-wrapper">
              <span class="read-more">Read Article</span>
              <span class="arrow">→</span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 3rem;
    padding-bottom: 6rem;
  }

  .subtitle {
    font-size: 1.1rem;
    line-height: 1.7;
    opacity: 0.8;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    border: 1px solid rgba(0,0,0,0.05);
    border-radius: var(--bubbly-radius); /* Using the 30px from app.css */
    background: white;
    transition: var(--transition-smooth);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 35px rgba(30, 33, 61, 0.12) !important;
    border-color: var(--cobalt-primary);
  }

  .category-tag {
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: 700;
    color: #5c67ff;
    margin-bottom: 12px;
  }

  .post-title {
    color: var(--cobalt-primary);
    margin-bottom: 1rem;
    line-height: 1.4;
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more-wrapper {
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--cobalt-primary);
    font-weight: 700;
    font-size: 0.9rem;
  }

  .arrow {
    transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  }

  .post-card:hover .arrow {
    transform: translateX(10px);
  }

  .post-card:hover .read-more {
    text-decoration: underline;
  }
</style>