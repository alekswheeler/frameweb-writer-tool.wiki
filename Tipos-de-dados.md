Você pode definir seus próprios tipos específicos do domínio do seu projeto. Para isso, é necessário criar um arquivo de configuração chamado `fwt.config.json` na raiz do seu projeto.

#### Estrutura do Arquivo de Configuração

O arquivo `fwt.config.json` deve conter um array de tipos personalizados:

```json
{
  "types": ["TipoCustomizado"]
}
```

#### Como Funciona

1. **Defina seus tipos**: Adicione os nomes dos tipos que deseja usar no array `types`
2. **Use na modelagem**: Você pode referenciar esses tipos normalmente em suas classes
3. **Validação automática**: O sistema validará se os tipos usados estão na lista de configuração

#### Comportamento

- **Com arquivo de configuração**: O sistema valida os tipos usados contra a lista definida
- **Sem arquivo de configuração**: Nenhuma validação de tipos personalizados é realizada
- **Tipos não definidos**: Recebem feedback visual diferenciado para indicar que não estão configurados