# Webpack

## What is Webpack?

Webpack is a **static module bundler** for JavaScript applications. It processes your application, builds a dependency graph, and outputs one or more bundles.

---

## Core Concepts

### Entry

The starting point for Webpack to begin building the dependency graph.

```js
// webpack.config.js
module.exports = {
  entry: './src/index.js',
  // Multiple entries
  entry: {
    app: './src/app.js',
    admin: './src/admin.js',
  },
};
```

### Output

Where Webpack emits the resulting bundles.

```js
const path = require('path');

module.exports = {
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true, // Clean dist folder before each build
  },
};
```

---

## Loaders

Loaders transform files into modules. Webpack only understands JavaScript and JSON natively — loaders let you process other file types.

### babel-loader

Transpiles modern JS/JSX/TS using Babel.

```js
module: {
  rules: [
    {
      test: /\.(js|jsx|ts|tsx)$/,
      exclude: /node_modules/,
      use: {
        loader: 'babel-loader',
        options: {
          presets: [
            '@babel/preset-env',
            '@babel/preset-react',
            '@babel/preset-typescript',
          ],
        },
      },
    },
  ],
}
```

### css-loader & style-loader

```js
{
  test: /\.css$/,
  use: ['style-loader', 'css-loader'], // Order matters: right to left
}
```

### file-loader / asset modules (Webpack 5)

```js
// Webpack 5 asset modules replace file-loader
{
  test: /\.(png|jpg|gif|svg)$/,
  type: 'asset/resource',
}
```

> [!tip] Loader Execution Order
> Loaders are applied **right to left** (or bottom to top). In `['style-loader', 'css-loader']`, `css-loader` runs first, then `style-loader`.

---

## Plugins

Plugins perform a wider range of tasks: bundle optimization, asset management, injection of environment variables, etc.

### HtmlWebpackPlugin

Generates an HTML file that includes all webpack bundles.

```js
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: './public/index.html',
      minify: { collapseWhitespace: true },
    }),
  ],
};
```

### MiniCssExtractPlugin

Extracts CSS into separate files for production.

```js
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, 'css-loader'],
      },
    ],
  },
  plugins: [
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css',
    }),
  ],
};
```

### DefinePlugin

Injects environment variables at compile time.

```js
const webpack = require('webpack');

module.exports = {
  plugins: [
    new webpack.DefinePlugin({
      'process.env.API_URL': JSON.stringify('https://api.example.com'),
      __DEV__: JSON.stringify(process.env.NODE_ENV !== 'production'),
    }),
  ],
};
```

---

## Code Splitting

Code splitting lets you split your code into various bundles that can be loaded on demand.

### Dynamic Imports

```js
// Lazy load a module
const loadModule = async () => {
  const { default: myModule } = await import('./myModule');
  myModule.init();
};

// React lazy loading
const Dashboard = React.lazy(() => import('./Dashboard'));
```

### SplitChunksPlugin

Built-in plugin for extracting common dependencies.

```js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
        common: {
          minChunks: 2,
          priority: -10,
          reuseExistingChunk: true,
        },
      },
    },
  },
};
```

> [!warning] Over-Splitting
> Too many chunks can hurt performance due to excessive HTTP requests. Find the balance between caching and request count.

---

## Tree Shaking

Tree shaking eliminates dead code — unused exports from modules.

### Requirements

1. Use **ES module syntax** (`import`/`export`).
2. Set `mode: 'production'` (enables minification + tree shaking).
3. Mark packages as side-effect-free via `sideEffects` in `package.json`.

```json
// package.json
{
  "sideEffects": false
}
```

```json
// Or specify files with side effects
{
  "sideEffects": ["*.css", "*.global.js"]
}
```

```js
// webpack.config.js
module.exports = {
  mode: 'production',
  optimization: {
    usedExports: true, // Mark unused exports
    minimize: true,     // Remove dead code
  },
};
```

---

## Source Maps

Source maps map compiled code back to the original source code for debugging.

```js
module.exports = {
  // Development: fast rebuilds, good quality
  devtool: 'eval-source-map',

  // Production: separate file, original source
  devtool: 'source-map',

  // Production (hidden): source map without reference in bundle
  devtool: 'hidden-source-map',
};
```

| devtool                  | Build   | Rebuild | Quality        |
| ------------------------ | ------- | ------- | -------------- |
| `eval`                   | Fast    | Fastest | Low            |
| `eval-source-map`        | Slow    | Fast    | Original       |
| `source-map`             | Slowest | Slowest | Original       |
| `cheap-module-source-map`| Medium  | Medium  | Original lines |

---

## Performance Optimization Tips

```js
module.exports = {
  // Cache builds for faster rebuilds
  cache: {
    type: 'filesystem',
  },

  // Resolve only necessary extensions
  resolve: {
    extensions: ['.js', '.jsx', '.ts', '.tsx'],
    alias: {
      '@': path.resolve(__dirname, 'src'),
    },
  },

  // Limit loader scope
  module: {
    rules: [
      {
        test: /\.js$/,
        include: path.resolve(__dirname, 'src'), // Only process src/
        use: 'babel-loader',
      },
    ],
  },
};
```

> [!tip] Use `webpack-bundle-analyzer`
> Run `npx webpack-bundle-analyzer dist/stats.json` to visualize bundle size and identify large dependencies.

---

## Complete Production Config Example

```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');
const TerserPlugin = require('terser-webpack-plugin');

module.exports = {
  mode: 'production',
  entry: './src/index.tsx',
  output: {
    filename: '[name].[contenthash:8].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
    publicPath: '/',
  },
  devtool: 'source-map',
  module: {
    rules: [
      {
        test: /\.(ts|tsx)$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, 'css-loader', 'postcss-loader'],
      },
      {
        test: /\.(png|jpg|gif|svg)$/,
        type: 'asset',
        parser: { dataUrlCondition: { maxSize: 8 * 1024 } },
      },
    ],
  },
  optimization: {
    minimize: true,
    minimizer: [new TerserPlugin(), new CssMinimizerPlugin()],
    splitChunks: { chunks: 'all' },
    runtimeChunk: 'single',
  },
  plugins: [
    new HtmlWebpackPlugin({ template: './public/index.html' }),
    new MiniCssExtractPlugin({ filename: '[name].[contenthash:8].css' }),
  ],
  resolve: {
    extensions: ['.ts', '.tsx', '.js', '.jsx'],
  },
  cache: { type: 'filesystem' },
};
```

---

## Key Takeaways

- Webpack is highly configurable but has a steep learning curve
- Use **loaders** for file transformation, **plugins** for broader tasks
- **Code splitting** via dynamic `import()` reduces initial bundle size
- **Tree shaking** requires ES modules and `sideEffects: false`
- Use `contenthash` in filenames for long-term caching
- Filesystem caching dramatically speeds up rebuilds
- Consider alternatives like Vite or Turbopack for new projects
