# Mercadolar

Site da rede de supermercados Mercadolar para quem compra no varejo ou no atacado e quer clube de fidelidade, cashback e promoções.

🌐 **Site:** [https://mercadolar.vercel.app/](https://mercadolar.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/MercadoLar](https://github.com/JorgeRamalho/MercadoLar)

## Sobre

O Mercadolar apresenta a rede com duas frentes de compra: o varejo do dia a dia e o atacado para quem leva volume. O site reúne ofertas, o clube de pontos e cashback, o cadastro de cliente e a lista de lojas, com a identidade visual da marca e o mascote Dolarzinho.

## Funcionalidades

- Página inicial com carrossel, números da rede, categorias e promoções em destaque
- Páginas de varejo e de atacado, cada uma com a proposta do canal
- Clube Mercadolar com os níveis Bronze, Prata, Ouro e Diamante, cashback e catálogo de prêmios
- Promoções filtráveis por encarte, clube, cashback, combos e atacado, também por departamento
- Cadastro em quatro etapas, com validação de CPF, telefone e e-mail e preenchimento do endereço pelo CEP (ViaCEP)
- Escolha do Clube, do MercadoCash e do cartão de crédito no mesmo formulário
- Lista de lojas de varejo, atacado ou ambos
- Páginas de termos de uso e de política de privacidade
- Metadados de busca e dados estruturados (JSON-LD) por página

## Tecnologias

- React 19 e TypeScript
- Vite
- Tailwind CSS
- React Router
- HTML
- Vitest e ESLint
- Node.js, para instalar dependências e rodar os scripts

## Como executar

É preciso ter o Node.js e o npm instalados. A integração contínua do repositório usa o Node.js 22.

```bash
git clone https://github.com/JorgeRamalho/MercadoLar.git
cd MercadoLar
npm install
npm run dev
```

O site abre em `http://localhost:5173`.

Para gerar a versão de produção, use `npm run build`. O resultado fica na pasta `dist`. Em seguida, `npm run preview` publica essa versão em `http://localhost:4173`.

## Estrutura do projeto

A documentação extra está em [`docs/`](docs/README.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Código-fonte da aplicação |
| `public/` | Arquivos estáticos e marca |
| `docs/` | Documentação extra |
| `scripts/` | Otimização de imagens e atalho para iniciar o site |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
