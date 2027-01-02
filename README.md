# Tesla Dual Charge

Simulador estático de carregamento de dois veículos elétricos.

## Funcionalidades

- Instalação monofásica ou trifásica (230 V; em trifásico os amperes são por fase).
- Potência contratada (kVA) e consumo da casa (kW), com a potência disponível para os carros.
- Limite conjunto para os carros, em kW ou em amperes: segue automaticamente a potência contratada menos o consumo da casa, e pode ser baixado à mão.
- Cada carro pode ser ligado ou desligado e tem limite próprio: 6 a 32 A em monofásico, 11 ou 22 kW em trifásico.
- Partilha igual, prioridade a um carro ou proporcional à energia em falta.

## Pressupostos

- 1 kVA é tratado como 1 kW e o consumo da casa é constante durante o carregamento.
- Em trifásico, a carga é considerada equilibrada entre as três fases.
- Um carro só carrega com pelo menos 6 A (1,38 kW em monofásico, 4,14 kW em trifásico). Se não chegar para os dois, carregam um de cada vez.

## Publicação no GitHub Pages

1. Colocar `index.html` e `.nojekyll` na raiz do repositório.
2. Em **Settings > Pages**, selecionar **Deploy from a branch**.
3. Escolher a branch principal (habitualmente `main`) e a pasta **/(root)**; guardar.

Não requer instalação, servidor ou dependências externas. As preferências são guardadas no armazenamento local do navegador.

**Nota:** simulação indicativa, não controla carregadores nem veículos.
