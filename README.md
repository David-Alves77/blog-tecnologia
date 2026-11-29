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

Resultados:

- ESLint executado sem erros.
- Quatro testes automatizados aprovados.
- Build de produção concluído com sucesso.
- Zero vulnerabilidades identificadas após a correção das dependências.

## Atualização de segurança

O Next.js foi atualizado da versão 16.4.3 para a versão 16.4.6.

Também foi executado o comando `npm audit fix` para corrigir vulnerabilidades nas dependências relacionadas ao ESLint e TypeScript.

Após a atualização, foram executados novamente os testes automatizados, lint e build, todos concluídos com sucesso.

Novas medições de performance foram realizadas após a publicação da versão atualizada.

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

O projeto original não possuía imagens nos artigos. As capas foram adicionadas já otimizadas para demonstrar as técnicas de compressão e carregamento sob demanda.

Não foi necessário substituir bibliotecas, pois o projeto já possuía poucas dependências principais.

## Metodologia de avaliação

- Ferramenta: Lighthouse do Chrome DevTools.
- Dispositivo das medições finais: Mobile.
- Categoria: Performance.
- Data da avaliação inicial: 24/11/2026.
- Período das medições finais: 28/11/2026 a 29/11/2026.
- Versão final do Next.js: 16.4.6.
- URL: https://blog-tecnologia-qq5n.vercel.app

Foram realizadas três medições finais após as otimizações e a atualização de segurança.

Foi utilizada a mediana dos resultados para reduzir a influência das variações entre execuções.

A versão exata do Lighthouse, as configurações de rede e o modo de navegação não foram registrados neste documento.

## Comparativo de performance

| Métrica | Antes | Depois (mediana) | Melhoria |
| --- | --- | --- | --- |
| Performance | 95 | 100 | +5 pontos |
| FCP | 1,0 s | 0,8 s | 20% |
| LCP | 2,6 s | 1,7 s | 34,6% |
| TBT | 150 ms | 80 ms | 46,7% |
| CLS | 0 | 0 | Estável |
| Speed Index | 1,0 s | 0,8 s | 20% |

### Medições finais após a otimização

| Métrica | Teste 1 | Teste 2 | Teste 3 | Mediana |
| --- | --- | --- | --- | --- |
| Performance | 99 | 100 | 100 | 100 |
| FCP | 0,8 s | 0,8 s | 0,8 s | 0,8 s |
| LCP | 1,7 s | 1,7 s | 1,4 s | 1,7 s |
| TBT | 130 ms | 60 ms | 80 ms | 80 ms |
| CLS | 0 | 0 | 0 | 0 |
| Speed Index | 0,8 s | 0,8 s | 0,8 s | 0,8 s |

### Destaques dos resultados

- Performance inicial: 95 pontos.
- Mediana de performance final: 100 pontos.
- Ganho de 5 pontos na pontuação geral.
- Duas das três medições atingiram 100 pontos.
- Menor LCP registrado: 1,4 s.
- Menor TBT registrado: 60 ms.
- CLS permaneceu em zero nas três medições.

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

A pontuação de performance passou de 95 para uma mediana de 100 pontos nas medições finais em Mobile.

O FCP apresentou redução de 20%, o LCP de 34,6%, o TBT de 46,7% e o Speed Index de 20%, considerando as medianas das três medições finais.

O CLS permaneceu em zero, demonstrando estabilidade visual nas medições realizadas.

Como foi realizada apenas uma medição inicial e não foram documentadas todas as condições de execução, não é possível atribuir toda a melhoria exclusivamente às alterações implementadas.

Além das otimizações de desempenho, foram realizadas atualizações de segurança nas dependências, mantendo todos os testes e validações funcionando corretamente.

O projeto demonstra a aplicação prática de técnicas de otimização de performance, segurança e integração contínua em aplicações web modernas.

## Autor

David Alves

Projeto desenvolvido durante o curso de Desenvolvedor Full Stack Python da EBAC.
