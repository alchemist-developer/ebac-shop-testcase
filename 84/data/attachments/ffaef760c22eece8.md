# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/discount-flow.spec.ts >> [E2E-DISCOUNT-002] Validar preço promocional cobrado no carrinho
- Location: tests/e2e/discount-flow.spec.ts:48:5

# Error details

```
Error: No visible product card with price and discount was found
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e2]:
    - text:            
    - banner [ref=e3]:
      - generic [ref=e5]:
        - generic:
          - link [ref=e8] [cursor=pointer]:
            - /url: https://lojaebac.ebaconline.art.br/
            - img "EBAC – Shop" [ref=e9]
          - navigation [ref=e10]:
            - list [ref=e12]:
              - listitem [ref=e13]:
                - link "Home" [ref=e14] [cursor=pointer]:
                  - /url: https://lojaebac.ebaconline.art.br/home/
              - listitem [ref=e16]:
                - link "Comprar" [ref=e17] [cursor=pointer]:
                  - /url: https://lojaebac.ebaconline.art.br/produtos/
                  - generic [ref=e18]: 
                  - text: Comprar
              - listitem [ref=e19]:
                - link "Blog" [ref=e20] [cursor=pointer]:
                  - /url: "#"
              - listitem [ref=e22]:
                - link "Categorias" [ref=e23] [cursor=pointer]:
                  - /url: "#"
              - listitem [ref=e24]:
                - link "Mais vendidos" [ref=e25] [cursor=pointer]:
                  - /url: "#"
          - generic [ref=e26]:
            - generic:
              - generic [ref=e27]: 
              - generic [ref=e31]:
                - 'button " Cart : R$0,00 0" [expanded] [ref=e36] [cursor=pointer]':
                  - generic [ref=e37]: 
                  - generic [ref=e39]:
                    - text: "Cart :"
                    - generic [ref=e40]: R$0,00
                  - generic [ref=e42]: "0"
                - link "0" [ref=e44] [cursor=pointer]:
                  - /url: https://lojaebac.ebaconline.art.br/lista-de-desejos/
                  - generic [aria-hidden] [ref=e45]: 
              - link "" [ref=e49] [cursor=pointer]:
                - /url: https://lojaebac.ebaconline.art.br/minha-conta/
              - generic [ref=e52]:
                - button "" [ref=e54] [cursor=pointer]
                - text: 
    - main [ref=e60]:
      - generic [ref=e63]:
        - figure [ref=e68]:
          - link [ref=e69] [cursor=pointer]:
            - /url: "#"
        - generic [ref=e72]:
          - figure [ref=e74]:
            - link [ref=e75] [cursor=pointer]:
              - /url: "#"
          - figure [ref=e77]:
            - link [ref=e78] [cursor=pointer]:
              - /url: "#"
        - generic [ref=e81]:
          - figure [ref=e83]:
            - link [ref=e84] [cursor=pointer]:
              - /url: "#"
          - figure [ref=e86]:
            - link [ref=e87] [cursor=pointer]:
              - /url: "#"
      - heading "Produtos sugeridos" [level=3] [ref=e97]
      - generic [ref=e104]:
        - heading "Produtos em destaque" [level=3] [ref=e105]
        - generic [ref=e106]:
          - tablist [ref=e107]:
            - listitem [ref=e108]:
              - link "All Categories" [ref=e109]:
                - /url: "#tab-CdIlV-0"
            - listitem [ref=e110]:
              - link "All Categories" [ref=e111] [cursor=pointer]:
                - /url: "#tab-CdIlV-1"
            - listitem [ref=e112]:
              - link "All Categories" [ref=e113] [cursor=pointer]:
                - /url: "#tab-CdIlV-2"
          - generic [ref=e116]:
            - generic [ref=e117]:
              - generic [ref=e119]:
                - generic [ref=e121]:
                  - figure [ref=e123]:
                    - link "Ingrid Running Jacket" [ref=e124] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/ingrid-running-jacket/
                    - generic [ref=e125]:
                      - generic:
                        - link "Selecione as opções para “Ingrid Running Jacket”":
                          - /url: https://lojaebac.ebaconline.art.br/product/ingrid-running-jacket/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=4104&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=4104&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e128]:
                    - heading [level=3] [ref=e129]:
                      - link "Ingrid Running Jacket" [ref=e130] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/ingrid-running-jacket/
                    - generic [ref=e131]:
                      - generic [ref=e132]: sssss
                      - generic [ref=e133]: (0)
                    - generic [ref=e134]: R$84,00
                - generic [ref=e138]:
                  - figure [ref=e140]:
                    - link "Augusta Pullover Jacket" [ref=e141] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/augusta-pullover-jacket/
                    - generic [ref=e142]:
                      - generic:
                        - link "Selecione as opções para “Augusta Pullover Jacket”":
                          - /url: https://lojaebac.ebaconline.art.br/product/augusta-pullover-jacket/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=4078&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=4078&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e145]:
                    - heading [level=3] [ref=e146]:
                      - link "Augusta Pullover Jacket" [ref=e147] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/augusta-pullover-jacket/
                    - generic [ref=e148]:
                      - generic [ref=e149]: sssss
                      - generic [ref=e150]: (0)
                    - generic [ref=e151]: R$57,00
                - generic [ref=e155]:
                  - figure [ref=e157]:
                    - link "Josie Yoga Jacket" [ref=e158] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/josie-yoga-jacket/
                    - generic [ref=e159]:
                      - generic:
                        - link "Selecione as opções para “Josie Yoga Jacket”":
                          - /url: https://lojaebac.ebaconline.art.br/product/josie-yoga-jacket/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=4062&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=4062&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e162]:
                    - heading [level=3] [ref=e163]:
                      - link "Josie Yoga Jacket" [ref=e164] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/josie-yoga-jacket/
                    - generic [ref=e165]:
                      - generic [ref=e166]: sssss
                      - generic [ref=e167]: (0)
                    - generic [ref=e168]: R$56,25
                - generic [ref=e172]:
                  - figure [ref=e174]:
                    - link "Stellar Solar Jacket" [ref=e175] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/stellar-solar-jacket/
                    - generic [ref=e176]:
                      - generic:
                        - link "Selecione as opções para “Stellar Solar Jacket”":
                          - /url: https://lojaebac.ebaconline.art.br/product/stellar-solar-jacket/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=4044&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=4044&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e179]:
                    - heading [level=3] [ref=e180]:
                      - link "Stellar Solar Jacket" [ref=e181] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/stellar-solar-jacket/
                    - generic [ref=e182]:
                      - generic [ref=e183]: sssss
                      - generic [ref=e184]: (0)
                    - generic [ref=e185]: R$75,00
                - generic [ref=e189]:
                  - figure [ref=e191]:
                    - link "Circe Hooded Ice Fleece" [ref=e192] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/circe-hooded-ice-fleece/
                    - generic [ref=e193]:
                      - generic:
                        - link "Selecione as opções para “Circe Hooded Ice Fleece”":
                          - /url: https://lojaebac.ebaconline.art.br/product/circe-hooded-ice-fleece/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=4028&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=4028&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e196]:
                    - heading [level=3] [ref=e197]:
                      - link "Circe Hooded Ice Fleece" [ref=e198] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/circe-hooded-ice-fleece/
                    - generic [ref=e199]:
                      - generic [ref=e200]: sssss
                      - generic [ref=e201]: (0)
                    - generic [ref=e202]: R$68,00
                - generic [ref=e206]:
                  - figure [ref=e208]:
                    - link "Eos V-Neck Hoodie" [ref=e209] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/eos-v-neck-hoodie/
                    - generic [ref=e210]:
                      - generic:
                        - link "Selecione as opções para “Eos V-Neck Hoodie”":
                          - /url: https://lojaebac.ebaconline.art.br/product/eos-v-neck-hoodie/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=4003&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=4003&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e213]:
                    - heading [level=3] [ref=e214]:
                      - link "Eos V-Neck Hoodie" [ref=e215] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/eos-v-neck-hoodie/
                    - generic [ref=e216]:
                      - generic [ref=e217]: sssss
                      - generic [ref=e218]: (0)
                    - generic [ref=e219]: R$54,00
                - generic [ref=e223]:
                  - figure [ref=e225]:
                    - link "Helena Hooded Fleece" [ref=e226] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/helena-hooded-fleece/
                    - generic [ref=e227]:
                      - generic:
                        - link "Selecione as opções para “Helena Hooded Fleece”":
                          - /url: https://lojaebac.ebaconline.art.br/product/helena-hooded-fleece/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=3987&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=3987&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e230]:
                    - heading [level=3] [ref=e231]:
                      - link "Helena Hooded Fleece" [ref=e232] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/helena-hooded-fleece/
                    - generic [ref=e233]:
                      - generic [ref=e234]: sssss
                      - generic [ref=e235]: (0)
                    - generic [ref=e236]: R$55,00
                - generic [ref=e240]:
                  - figure [ref=e242]:
                    - link "Ariel Roll Sleeve Sweatshirt" [ref=e243] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/product/ariel-roll-sleeve-sweatshirt/
                    - generic [ref=e244]:
                      - generic:
                        - link "Selecione as opções para “Ariel Roll Sleeve Sweatshirt”":
                          - /url: https://lojaebac.ebaconline.art.br/product/ariel-roll-sleeve-sweatshirt/
                          - generic: 
                          - text: Ver opções
                      - link "":
                        - /url: "#"
                      - generic:
                        - generic:
                          - link "Add to wishlist":
                            - /url: "?add_to_wishlist=3964&_wpnonce=2dda7be8a6"
                      - generic:
                        - link " ":
                          - /url: /?action=yith-woocompare-add-product&id=3964&_wpnonce=6bfda66fca
                          - generic: 
                          - text: 
                  - generic [ref=e247]:
                    - heading [level=3] [ref=e248]:
                      - link "Ariel Roll Sleeve Sweatshirt" [ref=e249] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/product/ariel-roll-sleeve-sweatshirt/
                    - generic [ref=e250]:
                      - generic [ref=e251]: sssss
                      - generic [ref=e252]: (0)
                    - generic [ref=e253]: R$39,00
              - link "view all" [ref=e256] [cursor=pointer]:
                - /url: https://lojaebac.ebaconline.art.br/produtos/
            - text:     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss     sssss
      - generic [ref=e259]:
        - generic [ref=e263]:
          - heading "Notícias recentes" [level=3] [ref=e264]
          - generic [ref=e266]:
            - generic [ref=e268]:
              - article [ref=e271]:
                - figure:
                  - link:
                    - /url: https://lojaebac.ebaconline.art.br/2021/05/08/ola-mundo/
                - generic [ref=e272]:
                  - heading [level=4] [ref=e274]:
                    - link "Olá, mundo!" [ref=e275] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2021/05/08/ola-mundo/
                  - generic [ref=e276]:
                    - generic [ref=e277]:
                      - generic [aria-hidden] [ref=e278]: 
                      - generic [ref=e279]: Posted on
                      - link [ref=e280] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2021/05/08/ola-mundo/
                        - time [ref=e281]: 8 de maio de 2021
                    - generic [ref=e282]:
                      - generic [ref=e283]: 
                      - link "1 Comment" [ref=e284] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2021/05/08/ola-mundo/#comments
                    - generic [ref=e285]:
                      - generic [aria-hidden] [ref=e286]: 
                      - link "qe" [ref=e287] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/author/qe/
              - article [ref=e290]:
                - figure [ref=e291]:
                  - link [ref=e292] [cursor=pointer]:
                    - /url: https://lojaebac.ebaconline.art.br/2016/01/28/donec-laoreet-massa-varius-elit-ullamco/
                - generic [ref=e293]:
                  - heading [level=4] [ref=e295]:
                    - link "Donec laoreet massa varius elit ullamco" [ref=e296] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2016/01/28/donec-laoreet-massa-varius-elit-ullamco/
                  - generic [ref=e297]:
                    - generic [ref=e298]:
                      - generic [aria-hidden] [ref=e299]: 
                      - generic [ref=e300]: Posted on
                      - link [ref=e301] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2016/01/28/donec-laoreet-massa-varius-elit-ullamco/
                        - time [ref=e302]: 28 de janeiro de 2016
                    - generic [ref=e303]:
                      - generic [ref=e304]: 
                      - link "6 Comments" [ref=e305] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2016/01/28/donec-laoreet-massa-varius-elit-ullamco/#comments
                    - generic [ref=e306]:
                      - generic [aria-hidden] [ref=e307]: 
                      - link "qe" [ref=e308] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/author/qe/
                  - generic [ref=e309]:
                    - text: Etiam consectetur nulla sed tempus finibus. Phasellus egestas arcu massa, id commodo est dignissim id. Donec euismod faucibus augue vitae porttitor.
                    - link "" [ref=e310] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2016/01/28/donec-laoreet-massa-varius-elit-ullamco/
              - article [ref=e314]:
                - figure [ref=e315]:
                  - link [ref=e316] [cursor=pointer]:
                    - /url: https://lojaebac.ebaconline.art.br/2016/01/28/proin-velit-metus-placerat-quis-enim-ve-posuere/
                - generic [ref=e317]:
                  - heading [level=4] [ref=e319]:
                    - link "Proin velit metus placerat quis enim ve, posuere" [ref=e320] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2016/01/28/proin-velit-metus-placerat-quis-enim-ve-posuere/
                  - generic [ref=e321]:
                    - generic [ref=e322]:
                      - generic [aria-hidden] [ref=e323]: 
                      - generic [ref=e324]: Posted on
                      - link [ref=e325] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2016/01/28/proin-velit-metus-placerat-quis-enim-ve-posuere/
                        - time [ref=e326]: 28 de janeiro de 2016
                    - generic [ref=e327]:
                      - generic [ref=e328]: 
                      - link "3 Comments" [ref=e329] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2016/01/28/proin-velit-metus-placerat-quis-enim-ve-posuere/#comments
                    - generic [ref=e330]:
                      - generic [aria-hidden] [ref=e331]: 
                      - link "qe" [ref=e332] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/author/qe/
                  - generic [ref=e333]:
                    - text: Phasellus aliquam libero semper, lobortis tortor eu, ultrices augue. Donec ut elit sit amet est tincidunt rutrum. Aenean elementum mi a nisi consequat aliquet. [...]
                    - link "" [ref=e334] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2016/01/28/proin-velit-metus-placerat-quis-enim-ve-posuere/
              - article [ref=e338]:
                - figure [ref=e339]:
                  - link [ref=e340] [cursor=pointer]:
                    - /url: https://lojaebac.ebaconline.art.br/2016/01/28/nam-ante-nibh-facilisis-et-diam-utante/
                - generic [ref=e341]:
                  - heading [level=4] [ref=e343]:
                    - link "Nam ante nibh, facilisis et diam utante" [ref=e344] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2016/01/28/nam-ante-nibh-facilisis-et-diam-utante/
                  - generic [ref=e345]:
                    - generic [ref=e346]:
                      - generic [aria-hidden] [ref=e347]: 
                      - generic [ref=e348]: Posted on
                      - link [ref=e349] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2016/01/28/nam-ante-nibh-facilisis-et-diam-utante/
                        - time [ref=e350]: 28 de janeiro de 2016
                    - generic [ref=e351]:
                      - generic [ref=e352]: 
                      - link "0 comment" [ref=e353] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/2016/01/28/nam-ante-nibh-facilisis-et-diam-utante/#respond
                    - generic [ref=e354]:
                      - generic [aria-hidden] [ref=e355]: 
                      - link "qe" [ref=e356] [cursor=pointer]:
                        - /url: https://lojaebac.ebaconline.art.br/author/qe/
                  - generic [ref=e357]:
                    - text: Donec mollis tristique dolor, id ultricies lorem laoreet eu. Sed porttitor leo eget felis aliquam, eu facilisis mauris ornare.
                    - link "" [ref=e358] [cursor=pointer]:
                      - /url: https://lojaebac.ebaconline.art.br/2016/01/28/nam-ante-nibh-facilisis-et-diam-utante/
            - generic:  
        - heading "Depoimentos" [level=3] [ref=e365]
    - contentinfo [ref=e374]:
      - generic [ref=e378]:
        - text: Copyright © 2021 - cena. All Rights Reserved. Powered by
        - link "ThemBay" [ref=e379] [cursor=pointer]:
          - /url: //thembay.com
    - text:     
  - text: 
  - status [ref=e382]
```

# Test source

```ts
  1  | import { Locator, Page } from '@playwright/test'
  2  | 
  3  | export interface DiscountedProductCard {
  4  |   card: Locator
  5  |   name: Locator
  6  |   originalPrice: Locator
  7  |   salePrice: Locator
  8  |   discountLabel: Locator
  9  |   productLink: Locator
  10 | }
  11 | 
  12 | export class HomePage {
  13 |   readonly page: Page
  14 |   readonly discountedProductCards: Locator
  15 | 
  16 |   constructor(page: Page) {
  17 |     this.page = page
  18 |     this.discountedProductCards = page.locator(
  19 |       '.product-block:has(.price del):has(.price ins):has(.saled)'
  20 |     )
  21 |   }
  22 | 
  23 |   async goto(): Promise<void> {
  24 |     await this.page.goto('/')
  25 |   }
  26 | 
  27 |   async selectRandomDiscountedProduct(): Promise<DiscountedProductCard> {
  28 |     const count = await this.discountedProductCards.count()
  29 |     const visibleCards: Locator[] = []
  30 | 
  31 |     for (let index = 0; index < count; index += 1) {
  32 |       const card = this.discountedProductCards.nth(index)
  33 | 
  34 |       if (await card.isVisible()) {
  35 |         visibleCards.push(card)
  36 |       }
  37 |     }
  38 | 
  39 |     if (visibleCards.length === 0) {
> 40 |       throw new Error('No visible product card with price and discount was found')
     |             ^ Error: No visible product card with price and discount was found
  41 |     }
  42 | 
  43 |     const card = visibleCards[Math.floor(Math.random() * visibleCards.length)]
  44 | 
  45 |     return {
  46 |       card,
  47 |       name: card.locator('.name, .product-title, h3, h4').first(),
  48 |       originalPrice: card.locator('.price del .amount').first(),
  49 |       salePrice: card.locator('.price ins .amount').first(),
  50 |       discountLabel: card.locator('.saled').first(),
  51 |       productLink: card.locator('a.product-image').first()
  52 |     }
  53 |   }
  54 | }
  55 | 
```