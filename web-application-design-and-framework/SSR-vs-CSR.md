# SSR vs CSR

## CSR

### Pros

- Fast render after initial load
- Faster navigation
- Lower server load
- Remarkable for web apps

### Cons

- Slower initial load
- Unpredictable performance – you never know if your user will open and ‘compile’ your website on a mobile device with a very slow internet connection or not updated browser
- Client-side routing solutions can delay web crawling
- SEO – if you not implemented correctly
- Initial req loads the page, CSS, layout, js,
- Some or all content is not included

## SSR

### Pros

- SEO friendly – SSR guarantees your pages are easily indexable by search engines
- Better performance for the user – User will see the content faster
- Social Media Optimization: When people try to post your link on Facebook, Twitter, etc. then a nice preview will show up with the page title, description, and image.
- Shared code with backend node
- User-machine is less busy

### Cons

- TTFB (Time to first byte) is slower; your server has to spend some time to prepare HTML for your page instead of sending almost empty HTML doc with link to javascript
- The server will be busier, can execute fewer request per second
- HTML doc will be bigger
- The page is viewable sooner, but it’s not interactive and the beginning, a user has to wait until react will be done executing
- Full page reload after routes change

## *Links*

- [SSR vs CSR (kb Epam)](https://kb.epam.com/display/EPMCJSCC/SSR+vs+CSR)
