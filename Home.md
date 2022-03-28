## Api Resources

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
- A classe deve extender a classe **ApiResource**, que é a classe base para todas as resources. Essa classe é abstrata.
  - A classe **ApiResource** precisa que o model seja passado como generico. 
- Sua classe deve conter o metodo **data**, que retorna um objeto de dados.
  - O metodo deve retornar um objeto de dados, pode ser baseado no model ou não, dependendo do que for necessário.
  - Para padronização, deve ser sempre imformado qual o tipo de retorno utilizado.
- A classe de resource possui a propiedade `model`, que é o model que será utilizado para criar os dados.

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

###