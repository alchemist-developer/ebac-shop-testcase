# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: api/cart-mutation.spec.ts >> [API-WC-CART-SOLD-INDIVIDUALLY-001] Rejeitar atualização para quantidade > 1 em produto sold_individually
- Location: tests/api/cart-mutation.spec.ts:37:5

# Error details

```
Error: No purchasable "simple" product found in the catalog
```

# Test source

```ts
  1  | import { APIRequestContext } from '@playwright/test'
  2  | import { StoreApi, StoreProduct, StoreProductDetail, StoreProductVariation } from './StoreApi'
  3  | 
  4  | const CATALOG_PAGE_SIZE = 100
  5  | 
  6  | async function fetchCatalog(request: APIRequestContext): Promise<StoreProduct[]> {
  7  |   const storeApi = new StoreApi(request)
  8  |   const response = await storeApi.getProducts(CATALOG_PAGE_SIZE)
  9  | 
  10 |   return (await response.json()) as StoreProduct[]
  11 | }
  12 | 
  13 | /**
  14 |  * Neste catálogo, todo produto "simple" é sold_individually (e vice-versa:
  15 |  * todo produto sold_individually é "simple"). Usado pelos cenários que
  16 |  * precisam especificamente desse comportamento (quantidade travada em 1).
  17 |  * Para testar quantidade > 1, ver findPurchasableVariation.
  18 |  */
  19 | export async function findPurchasableSimpleProduct(request: APIRequestContext): Promise<StoreProduct> {
  20 |   const products = await fetchCatalog(request)
  21 |   const product = products.find(
  22 |     (candidate) => candidate.is_purchasable && candidate.is_in_stock && candidate.type === 'simple'
  23 |   )
  24 | 
  25 |   if (!product) {
> 26 |     throw new Error('No purchasable "simple" product found in the catalog')
     |           ^ Error: No purchasable "simple" product found in the catalog
  27 |   }
  28 | 
  29 |   return product
  30 | }
  31 | 
  32 | export async function findNonPurchasableProduct(request: APIRequestContext): Promise<StoreProduct> {
  33 |   const products = await fetchCatalog(request)
  34 |   const product = products.find((candidate) => !candidate.is_purchasable)
  35 | 
  36 |   if (!product) {
  37 |     throw new Error('No non-purchasable product found in the catalog to exercise the negative flow')
  38 |   }
  39 | 
  40 |   return product
  41 | }
  42 | 
  43 | export async function findAnyProduct(request: APIRequestContext): Promise<StoreProduct> {
  44 |   const storeApi = new StoreApi(request)
  45 |   const response = await storeApi.getProducts(1)
  46 |   const [product] = (await response.json()) as StoreProduct[]
  47 | 
  48 |   if (!product) {
  49 |     throw new Error('Store API returned no products to derive currency formatting from')
  50 |   }
  51 | 
  52 |   return product
  53 | }
  54 | 
  55 | export interface PurchasableVariation {
  56 |   product: StoreProduct
  57 |   variation: StoreProductVariation
  58 | }
  59 | 
  60 | export async function findPurchasableVariation(request: APIRequestContext): Promise<PurchasableVariation> {
  61 |   const products = await fetchCatalog(request)
  62 |   const storeApi = new StoreApi(request)
  63 | 
  64 |   for (const product of products) {
  65 |     if (!(product.is_purchasable && product.is_in_stock && product.type === 'variable')) {
  66 |       continue
  67 |     }
  68 | 
  69 |     const detailResponse = await storeApi.getProduct(product.id)
  70 |     const detail = (await detailResponse.json()) as StoreProductDetail
  71 |     const [variation] = detail.variations
  72 | 
  73 |     if (variation) {
  74 |       return { product, variation }
  75 |     }
  76 |   }
  77 | 
  78 |   throw new Error('No purchasable variable product with an available variation found in the catalog')
  79 | }
  80 | 
```