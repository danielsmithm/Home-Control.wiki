# Modelagem framework
## Diagrama
![diagrama de classes](https://github.com/danielsmithm/Home-Control/blob/diagrama_classes/Modelo%201.png)
### Explicação
- Um imóvel é uma ```propriedade``` que possui um ```component```
- ```component``` pode ser um ```leaf``` ou ```módulo```, ```módulo``` pode ter outros ```módulos``` dentro dele
- ```usuários``` são ligados à esses ```módulo```
- ```leaf``` terão ```dispositivos```, ```embarcado``` e um ```monitor```

## Aplicações
- [Controle de uma casa](#controle-de-uma-casa)
- [Controle de um condomínio](#controle-de-um-condomínio)
- [Controle de um shopping](#controle-de-um-shopping)

### Controle de uma casa
#### Imóvel
- Uma casa é uma ```propriedade```
- A casa tem um ```módulo público``` *home*
  - *home* terá os ```módulos privados``` *quarto de fulano*, *quarto de cicrano* e etc
    - *quarto de fulano* terá o ```leaf``` *dispositivos quarto de fulano*
  - *home* terá os ```leafs``` *sala*, *cozinha*, *jardim*


### Controle de um condomínio
#### Imóvel
- Um condomínio é uma ```propriedade```
- O condomínio PAREI AQUI!!!!!!!!!! que possui ```módulos```  ***públicos*** e ***privados***.
- ```usuários``` são ligados à esses ```módulos```.
- ```módulos``` terão ```cômodos``` ou ```dispositivos``` dentro deles.
- ```cômodos``` terão ```dispositivos``` dentro deles.

### Pontos de extensão

#### Comportamentos de Interruptores:

- Verificar se está ligado.
- Ligar/Desligar interruptor.

#### Comportamentos de Sensores:

- Verificar valor atual.

#### Comportamentos de Potenciometros:

- Alterar valor.
- Recuperar valor atual.

### Controle de um shopping
#### Imóvel