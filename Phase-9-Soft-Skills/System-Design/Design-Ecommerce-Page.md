# Design an E-Commerce Product Page

## Requirements

Design a product page for an e-commerce platform — SEO-optimized, performant, with dynamic pricing, reviews, and variant selection.

### Functional Requirements

```markdown
- Display product details: name, description, images, price, variants
- Variant selection (size, color) with price/availability updates
- Image gallery with zoom and thumbnails
- Add to cart with quantity selection
- Customer reviews with ratings
- Related/recommended products
- Breadcrumb navigation
- Social sharing
```

### Non-Functional Requirements

```markdown
- LCP < 2.5 seconds
- SEO: ranked on Google for product keywords
- Structured data for rich search results
- Works without JavaScript (progressive enhancement)
- Mobile-first responsive design
- Performance budget: < 200KB JS, < 500KB total
```

---

## Architecture Diagram

```mermaid
graph TD
    subgraph Next.js App
        A[Product Page - ISR] --> B[ProductImages]
        A --> C[ProductInfo]
        A --> D[VariantSelector]
        A --> E[AddToCart]
        A --> F[Reviews - Client]
        A --> G[RelatedProducts]
    end
    
    subgraph Data Sources
        H[Product API] --> A
        I[Inventory API] --> D
        J[Reviews API] --> F
        K[Recommendations API] --> G
    end
    
    subgraph SEO
        L[JSON-LD Structured Data]
        M[Meta Tags / Open Graph]
        N[Sitemap.xml]
    end
    
    A --> L
    A --> M
```

---

## ISR for Product Pages

Use **Incremental Static Regeneration** to serve static pages that update periodically:

```tsx
// app/products/[slug]/page.tsx
import { Metadata } from 'next';

interface ProductPageProps {
  params: Promise<{ slug: string }>;
}

export async function generateStaticParams() {
  const products = await getTopProducts(1000); // Pre-render top 1000
  return products.map((p) => ({ slug: p.slug }));
}

export async function generateMetadata({ params }: ProductPageProps): Promise<Metadata> {
  const { slug } = await params;
  const product = await getProduct(slug);
  
  return {
    title: `${product.name} | MyStore`,
    description: product.description.slice(0, 160),
    openGraph: {
      title: product.name,
      description: product.description,
      images: [{ url: product.images[0].url, width: 1200, height: 630 }],
    },
  };
}

export default async function ProductPage({ params }: ProductPageProps) {
  const { slug } = await params;
  const product = await getProduct(slug);
  
  return (
    <main>
      <Breadcrumbs items={product.breadcrumbs} />
      <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
        <ProductGallery images={product.images} alt={product.name} />
        <div>
          <ProductInfo product={product} />
          <VariantSelector variants={product.variants} />
          <AddToCart productId={product.id} />
        </div>
      </div>
      <ProductReviews productId={product.id} />
      <RelatedProducts categoryId={product.categoryId} />
      <ProductJsonLd product={product} />
    </main>
  );
}

// Revalidate every 60 seconds
export const revalidate = 60;
```

> [!tip] Pre-render your top products, on-demand render the rest
> Use `generateStaticParams` for popular products. Long-tail products are SSR'd on first request, then cached.

---

## Structured Data (JSON-LD)

JSON-LD helps Google display rich product information in search results (price, rating, availability).

```tsx
function ProductJsonLd({ product }: { product: Product }) {
  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: product.name,
    description: product.description,
    image: product.images.map((img) => img.url),
    sku: product.sku,
    brand: {
      '@type': 'Brand',
      name: product.brand,
    },
    offers: {
      '@type': 'AggregateOffer',
      lowPrice: product.minPrice,
      highPrice: product.maxPrice,
      priceCurrency: 'USD',
      availability: product.inStock
        ? 'https://schema.org/InStock'
        : 'https://schema.org/OutOfStock',
      seller: {
        '@type': 'Organization',
        name: 'MyStore',
      },
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: product.averageRating,
      reviewCount: product.reviewCount,
    },
  };

  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
    />
  );
}
```

> [!note] Test your structured data
> Use Google's Rich Results Test (search.google.com/test/rich-results) to validate your JSON-LD.

---

## Image Gallery with Optimization

```tsx
import Image from 'next/image';
import { useState } from 'react';

function ProductGallery({ images, alt }: { images: ProductImage[]; alt: string }) {
  const [selectedIndex, setSelectedIndex] = useState(0);
  const selectedImage = images[selectedIndex];

  return (
    <div className="space-y-4">
      {/* Main Image */}
      <div className="relative aspect-square overflow-hidden rounded-lg bg-gray-100">
        <Image
          src={selectedImage.url}
          alt={`${alt} - Image ${selectedIndex + 1}`}
          fill
          sizes="(max-width: 768px) 100vw, 50vw"
          className="object-contain"
          priority={selectedIndex === 0} // Prioritize first image for LCP
          quality={85}
        />
      </div>

      {/* Thumbnails */}
      <div className="flex gap-2 overflow-x-auto">
        {images.map((image, index) => (
          <button
            key={image.id}
            onClick={() => setSelectedIndex(index)}
            className={`relative w-16 h-16 rounded-md overflow-hidden 
                       flex-shrink-0 border-2 transition-colors
                       ${index === selectedIndex ? 'border-blue-600' : 'border-transparent'}`}
            aria-label={`View image ${index + 1}`}
          >
            <Image
              src={image.url}
              alt=""
              fill
              sizes="64px"
              className="object-cover"
            />
          </button>
        ))}
      </div>
    </div>
  );
}
```

### Image Optimization Strategy

```mermaid
flowchart LR
    A[Original Image<br/>4000x4000 JPEG] --> B[Next.js Image Optimizer]
    B --> C[WebP / AVIF]
    B --> D[Responsive Sizes]
    D --> E["Mobile: 400px"]
    D --> F["Tablet: 600px"]
    D --> G["Desktop: 800px"]
```

---

## Add to Cart with Optimistic Updates

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { toast } from 'sonner';

function AddToCart({ productId, variantId }: AddToCartProps) {
  const [quantity, setQuantity] = useState(1);
  const queryClient = useQueryClient();

  const addToCartMutation = useMutation({
    mutationFn: (item: CartItem) => cartApi.addItem(item),
    onMutate: async (newItem) => {
      // Cancel outgoing cart queries
      await queryClient.cancelQueries({ queryKey: ['cart'] });
      
      // Snapshot previous cart
      const previousCart = queryClient.getQueryData<Cart>(['cart']);
      
      // Optimistically update
      queryClient.setQueryData<Cart>(['cart'], (old) => ({
        ...old!,
        items: [...(old?.items ?? []), { ...newItem, id: 'temp' }],
        totalItems: (old?.totalItems ?? 0) + newItem.quantity,
      }));
      
      return { previousCart };
    },
    onError: (_err, _item, context) => {
      // Rollback on error
      queryClient.setQueryData(['cart'], context?.previousCart);
      toast.error('Failed to add to cart. Please try again.');
    },
    onSettled: () => {
      // Refetch cart to sync with server
      queryClient.invalidateQueries({ queryKey: ['cart'] });
    },
    onSuccess: () => {
      toast.success('Added to cart!');
    },
  });

  return (
    <div className="space-y-4">
      <div className="flex items-center gap-3">
        <label htmlFor="quantity" className="font-medium">Qty:</label>
        <select
          id="quantity"
          value={quantity}
          onChange={(e) => setQuantity(Number(e.target.value))}
          className="border rounded-md px-3 py-2"
        >
          {Array.from({ length: 10 }, (_, i) => i + 1).map((n) => (
            <option key={n} value={n}>{n}</option>
          ))}
        </select>
      </div>
      <button
        onClick={() => addToCartMutation.mutate({ productId, variantId, quantity })}
        disabled={addToCartMutation.isPending}
        className="w-full bg-blue-600 text-white py-3 px-6 rounded-lg 
                   font-semibold hover:bg-blue-700 disabled:opacity-50"
      >
        {addToCartMutation.isPending ? 'Adding...' : 'Add to Cart'}
      </button>
    </div>
  );
}
```

---

## Related Products

```tsx
async function RelatedProducts({ categoryId }: { categoryId: string }) {
  const products = await getRelatedProducts(categoryId, 8);

  return (
    <section className="mt-16">
      <h2 className="text-2xl font-bold mb-6">You might also like</h2>
      <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
        {products.map((product) => (
          <ProductCard key={product.id} product={product} />
        ))}
      </div>
    </section>
  );
}
```

---

## Performance Budget

| Resource | Budget | Actual |
|---|---|---|
| Total JS | < 200KB | 150KB |
| Total CSS | < 50KB | 35KB |
| LCP Image | < 200KB | 120KB |
| Total Page Weight | < 500KB | 380KB |
| LCP | < 2.5s | 1.8s |
| FID | < 100ms | 45ms |
| CLS | < 0.1 | 0.02 |

> [!warning] Monitor Core Web Vitals continuously
> Use tools like Lighthouse CI, Web Vitals, or Vercel Analytics to catch regressions.

```mermaid
pie title Page Weight Distribution
    "JavaScript" : 150
    "CSS" : 35
    "Images (optimized)" : 120
    "Fonts" : 45
    "HTML" : 15
    "Other" : 15
```

---

## Data Model

```typescript
interface Product {
  id: string;
  slug: string;
  name: string;
  description: string;
  brand: string;
  sku: string;
  categoryId: string;
  breadcrumbs: Breadcrumb[];
  images: ProductImage[];
  variants: ProductVariant[];
  minPrice: number;
  maxPrice: number;
  inStock: boolean;
  averageRating: number;
  reviewCount: number;
}

interface ProductVariant {
  id: string;
  name: string; // "Red / Large"
  attributes: Record<string, string>; // { color: "Red", size: "L" }
  price: number;
  compareAtPrice?: number; // For sale display
  inventory: number;
  sku: string;
}

interface ProductImage {
  id: string;
  url: string;
  alt: string;
  width: number;
  height: number;
}
```

---

## Key Takeaways

> [!tip] E-commerce product page principles
> 1. **ISR for product pages** — instant loads with periodic revalidation
> 2. **JSON-LD structured data** — rich search results on Google
> 3. **Optimize LCP image** — priority loading, responsive sizes, modern formats
> 4. **Optimistic cart updates** — instant feedback, rollback on error
> 5. **Performance budget** — set limits and monitor continuously
> 6. **SEO metadata** — unique title, description, OG images per product
> 7. **Progressive enhancement** — works without JavaScript

---

## Further Reading

- [[Design-Search-Autocomplete]] — Product search functionality
- [[Design-Infinite-Scroll]] — Category listing pages
- [[Design-File-Upload]] — User-generated product photos/reviews
