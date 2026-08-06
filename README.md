<h1 align="center">NetStream Web</h1>
<h3 align="center">Part of the <a href="https://netstream.org">NetStream Project</a></h3>

---

<p align="center">
<img alt="Logo Banner" src="https://raw.githubusercontent.com/netstream/netstream-ux/master/branding/SVG/banner-logo-solid.svg?sanitize=true"/>
<br/>
<br/>
<a href="https://github.com/netstream/netstream-web">
<img alt="GPL 2.0 License" src="https://img.shields.io/github/license/netstream/netstream-web.svg"/>
</a>
<a href="https://github.com/netstream/netstream-web/releases">
<img alt="Current Release" src="https://img.shields.io/github/release/netstream/netstream-web.svg"/>
</a>
<a href="https://translate.netstream.org/projects/netstream/netstream-web/?utm_source=widget">
<img src="https://translate.netstream.org/widgets/netstream/-/netstream-web/svg-badge.svg" alt="Translation Status"/>
</a>
<br/>
<a href="https://opencollective.com/netstream">
<img alt="Donate" src="https://img.shields.io/opencollective/all/netstream.svg?label=backers"/>
</a>
<a href="https://features.netstream.org">
<img alt="Feature Requests" src="https://img.shields.io/badge/fider-vote%20on%20features-success.svg"/>
</a>
<a href="https://matrix.to/#/+netstream:matrix.org">
<img alt="Chat on Matrix" src="https://img.shields.io/matrix/netstream:matrix.org.svg?logo=matrix"/>
</a>
<a href="https://www.reddit.com/r/netstream">
<img alt="Join our Subreddit" src="https://img.shields.io/badge/reddit-r%2Fnetstream-%23FF5700.svg"/>
</a>
</p>

NetStream Web is the frontend used for most of the clients available for end users, such as desktop browsers, Android, and iOS. We welcome all contributions and pull requests! If you have a larger feature in mind please open an issue so we can discuss the implementation before you start. Translations can be improved very easily from our <a href="https://translate.netstream.org/projects/netstream/netstream-web">Weblate</a> instance. Look through the following graphic to see if your native language could use some work!

<a href="https://translate.netstream.org/engage/netstream/?utm_source=widget">
<img src="https://translate.netstream.org/widgets/netstream/-/netstream-web/multi-auto.svg" alt="Detailed Translation Status"/>
</a>

## Build Process

### Dependencies

- [Node.js](https://nodejs.org/en/download)
- npm (included in Node.js)

### Getting Started

1. Clone or download this repository.

   ```sh
   git clone https://github.com/netstream/netstream-web.git
   cd netstream-web
   ```

2. Install build dependencies in the project directory.

   ```sh
   npm install
   ```

3. Run the web client with webpack for local development.

   ```sh
   npm start
   ```

4. Build the client with sourcemaps available.

   ```sh
   npm run build:development
   ```

Review the [Contributing Guide](./CONTRIBUTING.md) for more information on our process and tech stack.
