## Top Shelf Seccionada (Sectioned)

Passo a Passo:

Para fazer uso da Top Shelf Seccionada deverá adicionada como Target do seu projeto a extensão TV Services Extension  que irá disponibilizar uma arquivo chamado Service Provider, o qual, será utilizado para configurar sua Top Shelf Interativa.

1. Adicionar a extensão TV Service Extension como Target do Projeto
2. Garantir que a variável topShelfStyle do protocolo TVTopShelfProvider está retornando a opção secioned. Caso não esteja habilitado isso, altere para:
```swift
   var topShelfStyle: TVTopShelfContentStyle {
     return .sectioned
   }
```
3. 

