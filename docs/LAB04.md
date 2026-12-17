# LAB 04: Service Portal

## O que era esperado

Dar à AuMiau uma vitrine própria no Service Portal:

- um portal novo em `/aumiau`, ligado à aplicação, com o logo e o ícone da loja;
- o menu do topo reduzido ao que o cliente usa: Base de Conhecimento e Requisições, além do perfil e do Tour;
- as cores da marca pelo Branding Editor: marrom `#4A362A`, turquesa `#159AA6` e laranja `#F5A623`, sobre fundo creme;
- uma homepage com o banner da loja no topo (estilo Cover) e o buscador com o texto da marca: "Como posso AUjudar?".

---

## Como foi feito

1. **Portal** criado no Service Portal Configuration: título AuMiau Pet Shop, sufixo `aumiau`, homepage Index, aplicação AuMiau Pet Shop, menu SP Header Menu e tema Coral, o mesmo do portal padrão. Logo `logo-aumiau.png` (com o texto alternativo AuMiau Pet Shop) e ícone `icon-aumiau.png` anexados no próprio registro.
2. **Menu do topo**: uma cópia do SP Header Menu dentro da aplicação, "AuMiau Header Menu", com dois itens, Base de Conhecimento (base de conhecimento, página `kb_view2`) e Requisições (página `my_requests`), cada um com a mesma condição de acesso do item original. O perfil e o Tour vêm do próprio widget do cabeçalho.
3. **Cores** no Branding Editor:

   | Uso | Cor |
   |---|---|
   | Primária, links e passar o mouse nos links do topo | turquesa `#159AA6` |
   | Destaque (Warning) | laranja `#F5A623` |
   | Texto e links do topo | marrom `#4A362A` |
   | Fundo da página | creme `#FBF6EE` |

4. **Homepage**: uma cópia da página Index dentro da aplicação, "AuMiau Home" (`aumiau_index`), feita com o *Clone Page*, e definida como homepage do portal. No primeiro container, o banner `banner-aumiau.png` como imagem de fundo, com estilo Cover. No buscador, pelas *Instance Options* (Ctrl + clique direito no título):
   - Title: Como posso AUjudar?
   - Short description: pesquise sua necessidade em nossa loja
   - Typeahead Search: `{title: 'Diga o que precisa aqui...', size: 'lg', color: 'default'}` (só o título mudou; tamanho e cor ficaram como estavam)

### Diferenças em relação ao enunciado

- **Cópias do menu e da página inicial.** O enunciado edita o SP Header Menu e a página Index. Os dois são registros padrão da plataforma, compartilhados com o portal `/sp`. Editar os originais mudaria também o `/sp` e deixaria essas mudanças fora da aplicação, e portanto fora do repositório. Por isso o menu e a página foram copiados para dentro da AuMiau, e as cópias foram ajustadas e ligadas ao portal. O `/sp` continuou como era.
- **Tom do creme.** O enunciado fala em fundo creme, mas não dá o código; foi usado `#FBF6EE`.
- **Altura do banner.** Com a altura padrão do container, o banner aparece cortado no topo. O enunciado não pede ajuste aqui; a correção da altura é uma das atividades extras (LAB06).

---

## Testes

| Verificação | Resultado |
|---|---|
| `/aumiau` abre | Abre, com o logo no topo e o ícone na aba |
| Menu do topo | Só Base de Conhecimento, Requisições, Tours e o perfil |
| Cores | Fundo creme, ícones e links turquesa, texto marrom |
| Homepage | Banner da loja, "Como posso AUjudar?", a descrição e "Diga o que precisa aqui..." no buscador |
| Portal padrão `/sp` | Sem mudança |

---

## Prática

### 1. Portal novo

![Registro do portal](prints/lab04-portal-registro.jpg)

![Portal /aumiau com o logo da loja](prints/lab04-portal-aumiau.jpg)

### 2. Menu do topo

![Cópia do menu, com dois itens](prints/lab04-menu-registro.jpg)

![Menu reduzido no portal](prints/lab04-menu-portal.jpg)

### 3. Branding

![Logo no Branding Editor](prints/lab04-branding-logo.jpg)

![Cores da marca](prints/lab04-branding-cores.jpg)

### 4. Homepage

![Instance Options do buscador](prints/lab04-buscador-opcoes.jpg)

![Homepage com banner e buscador](prints/lab04-home-final.jpg)
