# Guia de Uso do Template de Orçamento

Este template foi criado para facilitar a criação rápida de propostas de desenvolvimento de sites para diferentes tipos de negócios.

## 📋 Como Usar

### 1. Abra o arquivo `index.html`

### 2. Substitua os placeholders pelos dados do seu cliente

Os placeholders estão marcados entre colchetes `[ ]`. Procure por eles no arquivo e substitua pelos dados reais.

## 🔍 Lista Completa de Placeholders

### Informações Básicas
- `[TIPO DE NEGÓCIO]` - Tipo do negócio do cliente (ex: Academia, Clínica, Restaurante, Loja, etc.)
- `[NOME DA EMPRESA]` - Nome da empresa do cliente (se necessário)
- `[CIDADE]` - Cidade do cliente (se necessário)

### Seção: Apresentação / Hero
- `[TIPO DE NEGÓCIO]` - Tipo do negócio
- `[DESCRIÇÃO DO PROJETO]` - Descrição breve do que o site vai oferecer
- `[DESTAQUE PRINCIPAL]` - Frase de destaque sobre o benefício principal

### Seção: Sobre o Projeto
- `[TÍTULO DO PROJETO]` - Título descritivo do site
- `[SUBTÍTULO DO PROJETO]` - Subtítulo explicativo
- `[FUNCIONALIDADE 1]`, `[FUNCIONALIDADE 2]`, `[FUNCIONALIDADE 3]`, `[FUNCIONALIDADE 4]` - Funcionalidades específicas do projeto
- `[VALOR DO INVESTIMENTO]` - Valor estimado do desenvolvimento (ex: R$ 1.350,00)
- `[CONTATO / WHATSAPP]` - Número do WhatsApp (apenas números, ex: 5588981903220)
- `[MENSAGEM WHATSAPP]` - Mensagem pré-formatada para o WhatsApp (use URL encoding para espaços: %20)

### Seção: Benefícios
- `[BENEFÍCIO 1]`, `[BENEFÍCIO 2]`, `[BENEFÍCIO 3]` - Benefícios específicos do site

### Seção: Estrutura do Site
- `[PÁGINA 1]` - Descrição da página inicial
- `[PÁGINA 2]` - Descrição da página sobre
- `[PÁGINA 3]` - Descrição de outras páginas
- `[DESCRIÇÃO DA PÁGINA 3]` - Descrição detalhada da página 3

### Seção: Cronograma
- `[PRAZO DO PROJETO]` - Prazo estimado de entrega (ex: 15 a 30 dias)

### Seção: Domínio e Hospedagem
- `[EXEMPLO DE DOMÍNIO]` - Exemplo de domínio (ex: seunegocio.com.br)

### Seção: Materiais Necessários
- `[MATERIAL 1]`, `[MATERIAL 2]`, `[MATERIAL 3]` - Materiais específicos necessários

### Seção: Manutenção Opcional
- `[SERVIÇO MANUTENÇÃO 1]`, `[SERVIÇO MANUTENÇÃO 2]` - Serviços incluídos na manutenção
- `[VALOR MANUTENÇÃO]` - Valor do plano de manutenção mensal (ex: R$ 85,00)

### Seção: O que NÃO está incluso
- `[ITEM NÃO INCLUSO 1]`, `[ITEM NÃO INCLUSO 2]` - Itens que não estão incluídos

### Seção: Investimento
- `[VALOR DO INVESTIMENTO]` - Faixa de valores (ex: R$ 1.350,00 a R$ 2.500,00)
- `[PRAZO DO PROJETO]` - Prazo de entrega (ex: 15 a 30 dias)
- `[PERCENTUAL ENTRADA]` - Percentual do pagamento inicial (ex: 50%)
- `[PERCENTUAL FINAL]` - Percentual do pagamento final (ex: 50%)
- `[PERÍODO SUPORTE]` - Período de suporte incluído (ex: 7 dias)

### Seção: Chamada Final
- `[MENSAGEM WHATSAPP FINAL]` - Mensagem pré-formatada para aprovação do orçamento (use URL encoding)

### Seção: Rodapé / Créditos
- `[SEU NOME OU EMPRESA]` - Seu nome ou nome da sua empresa
- `[SUA FUNÇÃO]` - Sua função/título profissional (ex: Desenvolvedor Web)
- `[DESCRIÇÃO PROFISSIONAL]` - Breve descrição do seu trabalho

## 📝 Dicas Importantes

### Links do WhatsApp
Os links do WhatsApp devem seguir este formato:
```
https://wa.me/[CONTATO / WHATSAPP]?text=[MENSAGEM WHATSAPP]
```

**Importante:** A mensagem deve estar em URL encoding. Exemplos:
- Espaço = `%20`
- Vírgula = `%2C`
- Quebra de linha = `%0A`

Exemplo de mensagem codificada:
```
Ol%C3%A1%2C%20gostei%20da%20proposta%20e%20gostaria%20de%20conversar.
```

Você pode usar ferramentas online para codificar suas mensagens, como:
- https://www.urlencoder.org/

### Valores
- Use o formato brasileiro: `R$ 1.350,00`
- Para faixas de valores: `R$ 1.350,00 a R$ 2.500,00`

### Prazos
- Use formato claro: `15 a 30 dias` ou `10 a 45 dias`

## 🎨 Personalização Visual

O design e layout foram mantidos intactos conforme solicitado. Se precisar fazer ajustes visuais:

- **Cores:** Edite as variáveis CSS no arquivo `styles.css` (linhas 9-30)
- **Fontes:** A fonte Inter está sendo carregada do Google Fonts (pode ser alterada no `<head>`)

## ✅ Checklist de Edição

Antes de enviar a proposta, verifique:

- [ ] Todos os placeholders foram substituídos
- [ ] Links do WhatsApp estão funcionando corretamente
- [ ] Valores estão corretos e formatados
- [ ] Prazos estão de acordo com o projeto
- [ ] Informações de contato estão atualizadas
- [ ] Seu nome/empresa está no rodapé
- [ ] Todas as seções fazem sentido para o tipo de negócio do cliente

## 🚀 Pronto para Usar!

Após substituir todos os placeholders, você terá uma proposta profissional e personalizada pronta para enviar ao seu cliente.

