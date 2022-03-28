O uso de resources trata a resposta da API com um model, retornando somente os dados necessários.

### Criando Resource

Veja abaixo como criar os resources do sistema

#### Por terminal

    Futuro

#### Manual

Para criar uma resource, basta criar um arquivo na pasta **Resources** dentro do **Modulo** correto, o nome do arquivo é
composto pelo nome do resource com o sufixo **.resource**. Ex: **user.resource.ts**

- A classe precisa ser o **export default**.
- O nome da classe deve ser o nome da resource, por exemplo **UserResource**
- A classe deve extender a classe **ApiResource**, sendo a classe base para todas as resources. Essa classe é abstrata.
  - A classe **ApiResource** precisa que o model seja passado como parametro. 
- Sua classe deve conter o metodo **data**, que retorna um objeto de dados.
  - Para padronização, deve ser sempre informado qual o tipo de retorno utilizado.
- A classe de resource possui a propiedade `model`, que é o model que será utilizado para recuperar os dados.

Ex: User.resource.ts
```ts
import ApiResource from "App/Extras/ApiResources/ApiResource";

import User from "App/Models/User";

export default class UserResource extends ApiResource<User> {
  public data(): Partial<User> | any {
    return {
      uuid: this.model.uuid,
      name: this.model.name,
      email: this.model.email,
      created_at: this.model.created_at,
      updated_at: this.model.updated_at,
    };
  }
}
```
### Tipos de dados

O metodo **data** deve ser um objeto que contenha os dados que serão retornados. Esses dados devem ser baseados no model, ou não, dependendo do que for necessário.

No objeto pode conter todos os tipos de variaveis do TS, strings, numeros, arrays, objetos, etc.

Para usar dados de relacionamento com outros models, deve-se usar uma instancia da classe de recurso do outro modelo.
- Se a relação não tiver sido carregada, a resposta não ira mostrar a chave da relação.
- Se a relação for um array, deve-se usar um array de instancias.

```ts
import ApiResource from "App/Extras/ApiResources/ApiResource";

import User from "App/Models/User";

import StoreResource from "App/Modules/User/Resources/StoreResource";

export default class UserResource extends ApiResource<User> {
  public data(): Partial<User> | any {
    return {
      uuid: this.model.uuid,
      name: this.model.name,
      email: this.model.email,
      store: new StoreResource(this.model.store),
    };
  }
}
``` 
Também pode ser usado um objeto para representar a relação, porem não é recomendado, pois, se a relação não tiver sido carregada
ira gerar uma exceção.

```ts
return {
  uuid: this.model.uuid,
  name: this.model.name,
  email: this.model.email,
  store: {
    created_at: this.model.store.created_at,
    updated_at: this.model.store.updated_at,
  },
};
``` 


### Usando os Resource

Os resources podem ser utilizados tanto via controllers ou via services.

#### Controllers

Para utilizar em controllers,