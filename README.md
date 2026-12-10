# Automações FELEN

Projetos desenvolvidos para organizar e automatizar o dia a dia da FELEN, minha empresa de acessórios produzidos em impressão 3D e vendidos na Shopee e no TikTok Shop.

## Sobre o projeto

A FELEN é um pequeno negócio em que a mesma equipe produz, anuncia, vende e envia os produtos. Com o aumento dos pedidos, tarefas manuais como calcular preços, controlar vendas, emitir notas, acompanhar anúncios e produzir conteúdo passaram a tomar um tempo que deveria ir para a produção.

Este repositório documenta as soluções criadas para esses problemas. Cada uma partiu de uma necessidade real da operação: entender o processo, definir as regras de negócio, escolher a tecnologia, testar no dia a dia e ajustar. Algumas viraram ferramentas, outras rotinas padronizadas, e algumas permanecem como protótipos.

O objetivo é reduzir trabalho repetitivo, diminuir erros e apoiar decisões com dados de custo e desempenho. O código-fonte não faz parte deste repositório.

## Sistema de preços e vendas
**Propósito:** saber o custo e o lucro real de cada produto.

**Solução:** aplicativo de computador que reúne parâmetros de custo, produtos, vendas, despesas e análise mensal.

**Método:** cálculo do custo por peça (material, energia, embalagem, brinde e taxa de falhas) e das taxas de cada marketplace.

**Tecnologias:** Python, Tkinter, CSV e PyInstaller.

**No dia a dia:** facilita definir preços, acompanhar a margem e identificar produtos que precisam de ajuste.

## Calculadoras de custo no navegador
**Propósito:** precificar produtos de forma rápida, sem depender de internet.

**Solução:** ficha de custos e controle de vendas, com exportação de dados e backup.

**Tecnologias:** HTML, CSS, JavaScript e armazenamento local do navegador.

**No dia a dia:** permite simular preço e margem antes de anunciar.

## Emissão de notas e etiquetas (protótipo)
**Propósito:** reduzir o trabalho repetitivo do envio de pedidos.

**Solução:** fluxo de emissão de NF-e, organização da coleta e impressão de etiquetas.

**Método:** automação de navegador, registro do estado de cada pedido para evitar duplicidade e execução agendada.

**Tecnologias:** Python, Playwright, SumatraPDF e Agendador de Tarefas do Windows.

## Produção de vídeos de produto
**Propósito:** divulgar os produtos com frequência gastando menos tempo em edição.

**Solução:** montagem de vídeos verticais com cortes, legendas e trilha sonora.

**Tecnologias:** Python, NumPy e FFmpeg.

**No dia a dia:** reaproveita gravações em várias versões para Instagram, TikTok e anúncios.

## Estojo 3D personalizável
**Propósito:** atender pedidos personalizados sem modelar cada peça do zero.

**Solução:** geração do modelo 3D a partir do texto e das medidas escolhidas.

**Tecnologias:** Python, trimesh, Shapely e Matplotlib.

## Rotinas de operação
**Anúncios:** acompanhamento diário do desempenho no Shopee Ads, comparando com um período de referência e aplicando regra de parada para gasto sem venda.

**Cadastro de produtos:** padronização de fotos, título, descrição, dados fiscais e preço, com anúncios salvos como rascunho para revisão.

**Pedidos não pagos:** mensagem padrão pelo chat da Shopee para recuperar vendas.

**Estoque de insumos:** monitoramento automático da disponibilidade de filamentos no fornecedor com Distill.io.

## Competências aplicadas
Levantamento de necessidades, mapeamento de processos, automação de tarefas, organização de dados, análise de custos e margens, testes em operação real.
