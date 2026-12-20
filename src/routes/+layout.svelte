<script>
  import { asset, resolve } from '$app/paths';
  import { page } from '$app/state';
  import { site } from '#lib/site.js';

  let { children } = $props();
</script>

<svelte:head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{page.data.title}</title>
<meta name="description" content="{page.data.description}">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Familjen+Grotesk:ital,wght@0,400..700;1,400..700&family=Noto+Serif+Display:ital,wdth,wght@0,62.5..100,300..800;1,62.5..100,300..800&display=swap">

<link rel="stylesheet" href="{asset('assets/css/styles.css')}">
<script src="{asset('assets/js/main.js')}" defer></script>
</svelte:head>

<a class="skip" href="#main">Skip to content</a>

  <header class="site-header">
    <div class="wrap site-header__in">
      <a class="logo" href="{resolve('/')}" aria-label="Anther Flower Studio, home">
        <span class="logo__word">Anther</span><span class="logo__sub">Flower studio</span>
      </a>
      <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav">Menu <span aria-hidden="true">+</span></button>
      <nav class="nav" id="site-nav" aria-label="Main">
        <ul>
          <li><a href="{resolve('/')}" aria-current={page.route.id === '/' ? 'page' : undefined}>This week</a></li>
          <li><a href="{resolve('/pricing/')}" aria-current={page.route.id === '/pricing' ? 'page' : undefined}>Subscriptions</a></li>
          <li><a href="{resolve('/about/')}" aria-current={page.route.id === '/about' ? 'page' : undefined}>The studio</a></li>
          <li><a href="{resolve('/blog/')}" aria-current={['/blog', '/blog/page/[number]'].includes(page.route.id) ? 'page' : undefined}>Journal</a></li>
          <li><a href="{resolve('/contact/')}" aria-current={page.route.id === '/contact' ? 'page' : undefined}>Contact</a></li>
        </ul>
        <a class="btn" href="{resolve('/pricing/')}#plans">Subscribe <span class="arrow" aria-hidden="true">&rarr;</span></a>
      </nav>
    </div>
  </header>
{@render children()}
<footer class="site-footer">
    <div class="wrap">
      <div class="footer__grid">
        <div><p class="footer__blurb">A flower studio in Kensington, Philadelphia. Everything we sell was growing within sixty miles of the shop this Monday.</p></div>
        <div><h2>Read</h2><ul><li><a href="{resolve('/')}">This week</a></li><li><a href="{resolve('/pricing/')}">Subscriptions</a></li><li><a href="{resolve('/about/')}">The studio</a></li><li><a href="{resolve('/blog/')}">Journal</a></li><li><a href="{resolve('/contact/')}">Contact</a></li></ul></div>
        <div><h2>Studio</h2><ul><li>Tue to Sat, 9am to 6pm</li><li>Kensington, Philadelphia</li><li>Deliveries every Wednesday</li></ul></div>
        <div><h2>Write to us</h2><ul><li><a href="mailto:support@dreamr.design">support@dreamr.design</a></li><li><a href="{resolve('/contact/')}">Weddings and events</a></li><li><a href="{resolve('/')}#workshops">Workshops</a></li></ul></div>
      </div>
      <p class="footer__word" aria-hidden="true">Anther</p>
      <div class="footer__legal"><span>&copy; {new Date().getFullYear()} Anther Flower Studio. All rights reserved.</span><span>Grown close. Cut Monday. Yours by Wednesday.</span></div>
      <p class="theme-credit">Free theme by <a href="https://dreamr-design.github.io/dreamr-web" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
    </div>
  </footer>
{#if site.chatsy_agent_id}
<script src="https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js" data-agent-id="{site.chatsy_agent_id}" data-button-background-color="#2433c9" data-button-text-color="#FFFFFF"></script>
{/if}
{#if site.slapform_form_id}
<script src="https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js" defer></script>
{/if}
