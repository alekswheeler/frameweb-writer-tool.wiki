# Frame Web Writer Tool

## Estrutura Básica

A linguagem utiliza uma sintaxe declarativa para definir modelos de domínio baseados em UML e FrameWeb. Os arquivos possuem extensão `.fwt` e podem conter um ou mais pacotes.

**Estrutura mínima:**

```
Package NomeDoPacote {
    // Conteúdo do pacote
}
```

---

## Definição de Pacotes

Pacotes são containers que organizam classes e relacionamentos. Eles representam módulos ou subsistemas da aplicação.

**Sintaxe:**

```
Package NomeDoPacote {
    // Classes e relacionamentos
}
```

**Exemplo:**

```
Package ControleUsuario {
    Class Usuario { }
    Class Escolaridade { }
}
```

**Observações:**
- O nome do pacote deve seguir convenções PascalCase
- Múltiplos pacotes podem ser definidos no mesmo arquivo

---

## Definição de Classes

Classes representam entidades do domínio e podem conter atributos e participar de relacionamentos.

**Sintaxe básica:**

```
Class NomeDaClasse {
    nomeAtributo: tipo,
    outroAtributo: tipo { restricoes },
    nomeMetodo(parametros): tipoRetorno,
}
```

**Exemplos:**

```
Class Usuario {
    nome: string,
    email: string,
    login: string,
}
```

```
Class Person {
    firstName : string,
    lastName : string,
    birthDate : string,
}
```

**Classe completa com atributos e métodos:**

```
Class AuthenticateUserAction {
    login : string,
    password : string,
    errorMessage : string,
    executeLogin(name, login, password) : string,
    executeLogout() : string,
    executeRemindPassword() : string,
}
```

**Observações:**

- Cada atributo deve terminar com vírgula
- O bloco da classe pode estar vazio: `Class MinhaClasse { }`
- Atributos são declarados antes dos métodos
- **Parâmetros dos métodos não possuem tipo**
---

## Atributos e Propriedades

Atributos definem as características de uma classe, com tipo de dados e restrições opcionais.

### Tipos de Dados
Você pode definir seus próprios tipos específicos do domínio do seu projeto. Para isso, é necessário criar um arquivo de configuração chamado `fwt.config.json` na raiz do seu projeto. Veja [Tipos de dados](https://github.com/alekswheeler/frameweb-writer-tool/wiki/Tipos-de-dados).

### Sintaxe de Atributos

**Atributo simples:**

```
nomeAtributo: tipo,
```

**Atributo com restrições:**

```
nomeAtributo : tipo { restricao1, restricao2=valor },
```

### Restrições Disponíveis

- `notnull`: campo obrigatório
- `size=N`: tamanho específico (ex: `size=20`)
- `precision=tipo`: precisão de data (ex: `precision=date`)

E inúmeras outras que podem ser usadas seguindo as convenções do UML.

**Exemplos:**

```
Class Usuario {
    nome : string {notnull},
    login : string {notnull, size=20},
    senha : string {notnull, size=20},
    sexo : string {size=1},
}
```

```
Class Person {
    socialSecurityNumber : string {notnull},
    birthDate : string,
}
```

```
Class MedicalRecord {
    recordId : string {notnull},
    createdDate : string,
}
```

**Atributos de tipo customizado:**

```
Class Employee {
    workAddress : Address,
    employeeId: string,
}
```

## Métodos

Métodos definem o comportamento das classes, representando operações que podem ser executadas. Seguem a modelagem UML completa com tipo de retorno e parâmetros.

### Sintaxe

**Método sem parâmetros:**

```
nomeMetodo() : tipoRetorno,
```

**Método com parâmetros:**

```
nomeMetodo(parametro1, parametro2, parametro3) : tipoRetorno,
```

### Características dos Métodos

- **Tipo de retorno**: Obrigatório
- **Nome**: Identificador do método seguindo convenções camelCase
- **Parâmetros**: Lista de identificadores separados por vírgula (atualmente sem tipo especificado)
- **Terminador**: Todos os métodos devem terminar com vírgula

### Exemplos

**Métodos sem parâmetros:**

```
Class UserService {
    executeLogout(): string,
    isAuthenticated(): boolean,
    getTotalUsers(): number,
}
```

**Métodos com parâmetros:**

```
Class AuthenticateUserAction {
    executeLogin(name, login, password) : string,
    validateCredentials(username, password) : boolean,
    executeRemindPassword() : string,
}
```

**Classe completa com atributos e métodos:**

```
Class Usuario {
    nome : string {notnull},
    email : string {notnull},
    login : string {notnull, size=20},
    senha : string {notnull, size=20},
    autenticar(login, senha) : boolean,
    alterarSenha(senhaAntiga, senhaNova) : string,
    recuperarSenha(email) : string,
}
```

**Múltiplos métodos com diferentes assinaturas:**

```
Class ProductManager {
    productId : number,
    productName : string,
    price : number,
    createProduct(name, price, category) : string,
    updateProduct(id, name, price) : string,
    deleteProduct(id) : boolean,
    findProductById(id) : Product,
    listAllProducts() : Product,
    calculateDiscount(price, percentage) : number,
}
```

### Observações Importantes

- Os parâmetros atualmente **não possuem tipo declarado**, sendo apenas identificadores
- A ordem recomendada dentro da classe é: primeiro atributos, depois métodos
- Métodos podem ter o mesmo tipo de retorno que atributos (tipos primitivos ou customizados)
- A lista de parâmetros é opcional - métodos sem parâmetros usam `()`

---

## Relacionamentos

A linguagem suporta diferentes tipos de relacionamentos entre classes seguindo o padrão UML.

### Association (Associação Simples)

Representa relacionamentos bidirecionais entre classes com multiplicidades.

**Sintaxe:**

```
Association {
    ClasseA [multiplicidadeA] -> [multiplicidadeB] ClasseB
}
```

**Multiplicidades suportadas:**

- `[1]`: exatamente um
- `[0..1]`: zero ou um (opcional)
- `[*]`: zero ou muitos
- `[1..*]`: um ou muitos
- `[0..*]`: zero ou muitos (equivalente a `[*]`)

**Exemplos:**

```
Association {
    Usuario [*] -> [0..1] Escolaridade
    Usuario [*] -> [1] TipoUsuario
}
```

```
Association {
    Funcionalidade [*] -> [1..*] TipoUsuario
}
```

**Associação nomeada:**

```
Association areasDeInteresse {
    Usuario [*] -> [0..*] Area
}
```

### Aggregation (Agregação)

Representa relacionamentos "todo-parte" onde as partes podem existir independentemente do todo.

**Sintaxe:**

```
Agregation nomeRelacionamento {
    ClasseTodo [multiplicidade] -> [multiplicidade] ClasseParte
}
```

**Exemplo:**

```
Agregation subareas {
    Area [0..1] -> [*] Area
}
```

Este exemplo representa uma auto-agregação onde uma área pode conter sub-áreas.

---

## Herança

A linguagem suporta herança simples e múltipla através de blocos `Inheritance`.

**Sintaxe:**

**Forma explícita:**

```
Inheritance {
    ClasseFilha extends ClassePai
}
```

**Forma abreviada:**

```
Inheritance {
    ClasseFilha -> ClassePai
}
```

**Exemplos:**

**Herança simples:**

```
Inheritance {
    Doctor extends Employee
}
```

**Herança múltipla:**

```
Inheritance {
    Administrator -> Person
    Administrator -> Employee
}
```

**Múltiplas heranças em um bloco:**

```
Inheritance {
    Doctor extends Employee
    Nurse -> Employee
    Nurse -> Person
    Administrator -> Person
    Administrator -> Employee
}
```

**Observações:**

- Ambas as sintaxes (`extends` e `->`) são equivalentes
- Uma classe pode herdar de múltiplas classes (herança múltipla)
- Heranças podem ser agrupadas em um único bloco ou declaradas separadamente

---

## Importações

O sistema permite importar classes de outros arquivos para reutilização de modelos.

**Sintaxe:**

```
import Classe1, Classe2 from "caminho/arquivo.fwt";
```

**Exemplo:**

```
import Person, Address from "./medical-core.fwt";

@domain
Package HospitalStaff {
    Class Employee {
        Address: workAddress,
    }
    
    Class Administrator {
        string: accessLevel,
    }
    
    Inheritance {
        Administrator -> Person
    }
}
```

**Observações:**

- O caminho do arquivo deve estar entre aspas duplas
- Pode-se importar múltiplas classes em uma única declaração
- Caminhos relativos usam `./` para o diretório atual
- Classes importadas podem ser usadas normalmente em atributos, heranças e relacionamentos

---

## Anotações e Estereótipos

Anotações modificam o comportamento ou características de pacotes e classes seguindo padrões do FrameWeb.

### Anotações de Pacote

**`@domain`**: Marca um pacote como modelo de domínio

```
@domain
Package MeuDominio {
    // classes do domínio
}
```

### Anotações de Classe

**`@persistent`**: Indica que a classe deve ser persistida em banco de dados

```
@persistent
Class Doctor {
    string: licenseNumber,
}
```

**`@transient`**: Indica que a classe não deve ser persistida

```
@transient
Class Administrator {
    string: accessLevel,
}
```

**Exemplo completo:**

```
@domain
Package HospitalStaff {
    @persistent
    Class Doctor {
        string: licenseNumber,
        string: specialization,
    }
    
    @transient
    Class Administrator {
        string: accessLevel,
        string: department,
    }
}
```

**Observações:**

- Classes sem anotações têm comportamento padrão (geralmente persistente)
- As anotações devem aparecer imediatamente antes da declaração
- Anotações seguem o padrão `@nomeAnotacao`

---

## Exemplos Completos

### Exemplo 1: Sistema de Controle de Usuários

```
// Modelo de Domínio do pacote _controleusuario_ do Portal do LabES
// https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/souza-masterthesis07.pdf

@domain
Package ControleUsuario {
    Class Usuario {
        string: nome {notnull},
        string: dtNascimento {precision=date},
        string: sexo {size=1},
        string: instituicao,
        string: profissao,
        string: endereco,
        string: telefoneContato,
        string: email {notnull},
        string: login {notnull, size=20},
        string: senha {notnull, size=20},
    }
    
    Class Escolaridade {
        string: nome {notnull}, 
    }

    Class TipoUsuario {
        string: nome {notnull},
        string: descricao,
    }

    Class Area {
        string: nome,
        string: descricao,
    }

    Class Funcionalidade{
        string: nome,
        string: descricao,
    }

    Association {
        Usuario [*] -> [0..1] Escolaridade
        Usuario [*] -> [1] TipoUsuario
    }

    Association {
        Funcionalidade [*] -> [1..*] TipoUsuario
    }

    Agregation subareas {
        Area [0..1] -> [*] Area
    }

    Association areasDeInteresse {
        Usuario [*] -> [0..*] Area
    }
}
```

### Exemplo 2: Sistema Hospitalar Modular

```
// Arquivo: medical-core.fwt
@domain
Package MedicalCore {
    Class Person {
        firstName: string,
        lastName: string,
        birthDate: string,
        gender: string,
        @id socialSecurityNumber: string {notnull},
    }
    
    Class Address {
        street: string,
        city: string,
        state: string,
        zipCode: string,
    }
    
    Class MedicalRecord {
        @id recordId: number {notnull},
        createdDate: string,
        lastUpdated: string,
    }
}

// Arquivo: hospital-staff.fwt
import Person, Address from "./medical-core.fwt";

@domain
Package HospitalStaff {
    Class Employee {
        employeeId: string,
        hireDate: string,
        salary: number,
        workAddress: Address,
    }
    
    @persistent
    Class Doctor {
        licenseNumber: string,
        specialization: string,
        yearsOfExperience: number,
    }
    
    Class Nurse {
        certificationLevel: string,
        department: string,
    }
    
    @transient
    Class Administrator {
        accessLevel: string,
        department: string,
    }

    
    Inheritance {
        Doctor extends Employee
    }
    
    Inheritance {
        Nurse extends Person
    }
    
    Inheritance {
        Nurse -> Employee
    }
    
    Inheritance {
        Administrator -> Person
    }
    
    Inheritance {
        Administrator -> Employee
    }
}


```
