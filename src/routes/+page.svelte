<script>
</script>

<div class="container">
  <div class="content">
    <h1 class="title">STAR LINES</h1>
    <p class="tagline">Chart routes. Deliver cargo. Don't let the stars down.</p>

    <nav class="nav">
      <a href="/privacy">privacy</a>
      <span class="divider">/</span>
      <a href="/support">support</a>
    </nav>
  </div>

  <footer class="footer">
    A game by <a href="https://justinj.dev" target="_blank" rel="noopener noreferrer">Justin Jones</a>
  </footer>
</div>

<style>
  :global(body) {
    margin: 0;
    padding: 0;
  }

  .container {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    min-height: 100vh;
    background-color: var(--color-bg);
    color: var(--color-text);
    font-family: var(--font-mono);
    padding: 2rem;
  }

  .content {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    flex: 1;
    text-align: center;
  }

  .title {
    font-size: 4rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    color: var(--color-accent);
    margin: 0;
    text-shadow: 0 0 20px rgba(0, 229, 255, 0.3);
    line-height: 1.2;
  }

  .tagline {
    font-size: 1rem;
    color: var(--color-text-muted);
    margin: 2rem 0 0 0;
    letter-spacing: 0.05em;
    font-weight: 400;
  }

  .nav {
    display: flex;
    gap: 1rem;
    margin-top: 3rem;
    align-items: center;
    justify-content: center;
  }

  .nav a {
    color: var(--color-text-muted);
    text-decoration: none;
    font-size: 0.9rem;
    letter-spacing: 0.05em;
    transition: color 0.2s ease;
  }

  .nav a:hover {
    color: var(--color-accent);
  }

  .divider {
    color: var(--color-text-muted);
    opacity: 0.5;
  }

  .footer {
    font-size: 0.85rem;
    color: var(--color-text-muted);
    margin-bottom: 2rem;
    letter-spacing: 0.02em;
  }

  .footer a {
    color: var(--color-accent);
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .footer a:hover {
    color: var(--color-accent-hover);
  }

  @media (max-width: 640px) {
    .title {
      font-size: 2.5rem;
    }

    .container {
      padding: 1.5rem;
    }
  }
</style>
