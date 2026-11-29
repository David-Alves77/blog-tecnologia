# Blog de Tecnologia

Aplicação front-end desenvolvida com Next.js, React, TypeScript e Tailwind CSS, com artigos sobre programação, Python, React e Next.js.

## Site publicado

https://blog-tecnologia-qq5n.vercel.app

## Tecnologias utilizadas

- Next.js 16.4.6
- React
- TypeScript
- Tailwind CSS
- ESLint
- GitHub Actions
- Vercel
- Lighthouse

## Como executar

Clone o repositório:

```bash
git clone https://github.com/David-Alves77/blog-tecnologia.git
cd blog-tecnologia
```

Instale as dependências:

```bash
npm ci
```

Inicie o projeto:

```bash
npm run dev
```

Acesse http://localhost:3000.

## Testes e validações

```bash
npm run lint
npm run test
npm run build
npm audit
```

Resultados da validação:

- ESLint executado sem erros.
- Quatro testes automatizados aprovados.
- Build de produção concluído com sucesso.
- Zero vulnerabilidades identificadas pelo npm audit.

## Atualização de segurança

O Next.js foi atualizado da versão 16.4.3 para a versão 16.4.6.

Também foi executado o comando `npm audit fix` para corrigir vulnerabilidades nas dependências relacionadas ao ESLint e TypeScript.

Após a atualização, todos os testes, lint e build foram executados novamente com sucesso.

## Pipeline CI/CD

O projeto utiliza GitHub Actions para automatizar:

- Instalação de dependências.
- Verificação de código com ESLint.
- Execução de testes automatizados.
- Build de produção.
- Deploy automático na Vercel.

A validação ocorre em pushes e pull requests para a branch main.

O deploy ocorre após a validação bem-sucedida de um push na branch main.

## Otimização de performance

O projeto foi submetido a uma análise de performance utilizando o Lighthouse do Chrome DevTools.

O objetivo foi identificar gargalos, otimizar recursos e comparar os resultados antes e depois das alterações.

### Gargalos identificados

- Requisições que bloqueavam a renderização.
- JavaScript legado.
- JavaScript não utilizado.
- Tarefas longas na thread principal.
- Carregamento desnecessário de fontes personalizadas.
- Pré-carregamento automático de páginas.

### Melhorias aplicadas

- Remoção das fontes Geist e Geist Mono.
- Utilização de fontes nativas do sistema.
- Simplificação do CSS global.
- Remoção de referências de código desnecessárias.
- Desativação do prefetch automático dos artigos.
- Adição de três capas otimizadas em WebP.
- Redimensionamento das imagens para 640 x 320 pixels.
- Utilização do componente Image do Next.js.
- Configuração de suporte a WebP e AVIF.
- Lazy loading nas imagens secundárias.
- Priorização do carregamento da primeira imagem.
- Definição das dimensões das imagens para evitar CLS.
- Minificação automática pelo build de produção do Next.js.

O projeto original não possuía imagens nos artigos. As capas foram adicionadas já otimizadas para demonstrar técnicas de compressão e carregamento sob demanda.

Não foi necessário substituir bibliotecas, pois o projeto já possuía poucas dependências principais.

## Metodologia de avaliação

- Ferramenta: Lighthouse do Chrome DevTools.
- Versão do Lighthouse: PREENCHER.
- Dispositivo: PREENCHER.
- Modo de análise: Navigation (confirmar).
- Categoria: Performance.
- Configuração de rede: PREENCHER.
- Data da medição inicial: PREENCHER.
- Data das medições finais: PREENCHER.
- URL: https://blog-tecnologia-qq5n.vercel.app

Foram realizadas três medições após as otimizações para reduzir a influência das variações de desempenho entre execuções.

## Comparativo de performance

| Métrica | Antes | Depois (mediana) | Melhoria |
| --- | --- | --- | --- |
| Performance | 95 | PREENCHER | PREENCHER |
| FCP | 1,0 s | 1,0 s | Estável |
| LCP | 2,6 s | 2,4 s | 7,7% |
| TBT | 150 ms | 110 ms | 26,7% |
| CLS | 0 | 0 | Estável |
| Speed Index | 1,0 s | 1,0 s | Estável |

### Medições após a otimização

| Métrica | Teste 1 | Teste 2 | Teste 3 |
| --- | --- | --- | --- |
| Performance | 97 | PREENCHER | 98 |
| FCP | 1,0 s | 1,0 s | 1,0 s |
| LCP | 2,4 s | 2,5 s | 2,3 s |
| TBT | 110 ms | 240 ms | 50 ms |
| CLS | 0 | 0 | 0 |
| Speed Index | 1,0 s | 1,0 s | 1,0 s |

### Melhor resultado registrado

- Performance inicial: 95 pontos.
- Performance final registrada: 98 pontos.
- Ganho observado: 3 pontos.
- Redução do LCP: 11,5%.
- Redução do TBT: 66,7%.
- Redução de tarefas longas: de 4 para 2 ocorrências.

## Relatórios do Lighthouse

### Antes da otimização

![Relatório inicial do Lighthouse](relatorios/antes.png)

### Diagnósticos iniciais

![Diagnósticos iniciais](relatorios/diagnostico-antes.png)

### Depois da otimização

![Relatório final do Lighthouse](relatorios/depois.png)

### Métricas finais

![Métricas finais do Lighthouse](relatorios/metricas-depois.png)

## Comparativo visual

| Antes da otimização | Depois da otimização |
| --- | --- |
| ![Antes](relatorios/antes.png) | ![Depois](relatorios/depois.png) |

## Conclusão

As otimizações permitiram obter melhorias nas métricas de carregamento e processamento do navegador, mesmo com a inclusão de três imagens no projeto.

A pontuação de performance passou de 95 para 98 pontos no melhor resultado registrado.

A mediana das métricas de tempo foi calculada utilizando três medições finais para reduzir a influência das variações do Lighthouse.

Como foi realizada apenas uma medição inicial, não é possível atribuir toda a melhoria exclusivamente às alterações implementadas.

Além das otimizações de desempenho, foram realizadas atualizações de segurança nas dependências, mantendo todos os testes e validações funcionando corretamente.

O projeto demonstra a aplicação prática de técnicas de otimização de performance, segurança e integração contínua em aplicações web modernas.

## Autor

David Alves

Projeto desenvolvido durante o curso de Desenvolvedor Full Stack Python da EBAC.
