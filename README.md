# VassCommerce Web

Painel de produtos desenvolvido em React + Vite que consome a API REST Spring Boot do VassCommerce.

## Pré-requisitos
- Node.js 22 ou 24
- Java (JDK) 17 ou superior

## Como rodar

### 1. Subir a API (backend)
Na pasta da API (`vasscommerce-api`), execute:

```bash
java -jar vasscommerce-api.jar
```

Caso esteja rodando a partir do código-fonte com Maven Wrapper:

```bash
# Windows (PowerShell)
.\mvnw.cmd spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

Aguarde a mensagem `Started VassCommerceApiApplication`. A API fica disponível em `http://localhost:8080` (Swagger em `http://localhost:8080/swagger-ui.html`). Mantenha esse terminal aberto.

### 2. Subir o front-end
Em outro terminal, dentro da pasta `vasscommerce-web`:

```bash
npm install
npm run dev
```

Acesse `http://localhost:5173`. As requisições para `/api` são redirecionadas automaticamente para `http://localhost:8080` pelo proxy configurado no Vite.

### Verificação e build de produção

```bash
npm run lint
npm run build
npm run preview
```

O preview da versão de produção abre em `http://localhost:4173`.

## Telas
- **Vitrine (`CatalogoPage`):** lista os produtos em cartões com selo de promoção e preço antigo riscado, aviso de **Esgotado** quando o estoque zera, filtro por categoria (requisição na API), busca por nome (filtragem derivada no cliente) e exclusão com confirmação.
- **Formulário (`ProdutoFormPage`):** usado tanto para cadastrar (`POST`) quanto para editar (`PUT`) produtos, exibindo os erros de validação por campo (`400`) e os erros de regra de negócio no topo (`422`).

## Organização das pastas

```text
src/
├── App.jsx                        # Controle de telas (vitrine/formulário) e avisos
├── main.jsx                       # Ponto de entrada do React
├── index.css                      # Variáveis de cor e estilos globais
├── shared/                        # Recursos compartilhados entre features
│   ├── api/http.js                # Cliente HTTP único (request e ApiError)
│   ├── components/                # Aviso, Cabecalho, Campo e barrel (index.js)
│   └── utils/formatarMoeda.js     # Formatação de moeda em BRL
└── features/
    └── catalogo/                  # Feature de produtos e categorias
        ├── index.js               # Exportação pública das páginas da feature
        ├── services/              # Chamadas HTTP (categoriasService e produtosService)
        ├── hooks/                 # Hooks customizados (useCategorias, useProdutos, useProduto)
        ├── components/            # ProdutoCard, ListaProdutos, FiltroProdutos, ProdutoForm
        ├── pages/                 # CatalogoPage e ProdutoFormPage
        └── utils/                 # Conversão formulário <-> DTO e validação local
```
