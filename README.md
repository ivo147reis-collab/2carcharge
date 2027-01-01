# 2CarCharge

Simulador estático de carregamento de dois veículos elétricos, em português (Portugal).

## Funcionalidades

- Simulação de dois veículos, com estado de carga, capacidade e objetivo configuráveis.
- Modos de partilha igual, prioridade ao veículo 1/2 e **Auto Balanced**.
- Auto Balanced distribui a potência disponível em função da energia em falta, respeitando como referência 6 A mínimos e 32 A máximos por veículo a 230 V.
- Estimativa de energia na bateria, energia retirada da rede, perdas, duração e custo.
- Gráfico de evolução do estado de carga e fases de carregamento.
- Preferências guardadas localmente no navegador.

## Publicação no GitHub Pages

1. Manter `index.html` e `.nojekyll` na raiz do repositório.
2. Em **Settings > Pages**, selecionar **Deploy from a branch**.
3. Escolher a branch `main` e a pasta `/(root)`; guardar.

Não requer instalação, servidor ou dependências externas.

## Limitações importantes

- É um simulador indicativo: não comunica com os Tesla, V2C Trydan ou contador da habitação.
- A potência configurada é o limite conjunto reservado aos carregadores, em kW. Não é equivalente à potência contratada da habitação em kVA.
- O mínimo de 6 A e o máximo de 32 A são limites de referência por carregador; a instalação elétrica, o controlo dinâmico de potência e as configurações dos equipamentos prevalecem.
- A estimativa usa uma eficiência AC global configurável e uma tarifa simples constante. Ainda não modela períodos vazio/fora de vazio nem consumos domésticos variáveis.
