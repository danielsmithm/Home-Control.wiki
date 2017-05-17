# Modelagem framework
## Estrutura
![diagrama de classes](https://github.com/danielsmithm/Home-Control/blob/diagrama_classes/Modelo%201.png)
### Imóvel
- Um imóvel é uma ```propriedade``` que possui ```módulos``` ***públicos*** e ***privados***. 
- ```usuários``` são ligados à esses ```módulos```
- ```módulos``` terão ```cômodos``` ou ```dispositivos``` dentro deles
- ```cômodos``` terão ```dispositivos``` dentro deles
### Monitoramento
- Um ```monitor``` blá

## Aplicações
- [Controle de uma casa](#controle-de-uma-casa)
- [Controle de um condomínio](#controle-de-um-condomínio)
- [Controle de um shopping](#controle-de-um-shopping)

### Controle de uma casa
#### Imóvel
- Uma casa é uma ```propriedade```
- A casa tem um ```módulo``` ***público*** com os ```cômodos``` *sala*, *cozinha* e etc.
- A casa terá ```módulos``` ***privado*** para controlar ```cômodos``` que tenham acesso por um conjunto *x* de ```usuários```
- Os ```cômodos``` terão ```dispositivos``` neles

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