---
theme: default
size: 4:3
marp: true
paginate: true
_paginate: false
title: Aula 16: Serviços REST
author: Diego Cirilo

---
<style>
img {
  display: block;
  margin: 0 auto;
}
</style>

# <!-- fit --> Programação Orientada a Serviços

### Prof. Diego Cirilo

**Aula 16**: Serviços REST

---
# Desenvolvendo Serviços

- Até agora: consumimos APIs prontas (Python, JS, React).
- Agora: vamos criar o serviço.
- Sistema monolítico: o servidor monta o HTML.
- Serviço: o servidor só entrega dados (JSON).
- Um mesmo serviço atende vários clientes: web, mobile, terceiros.
- SaaS: *Software as a Service*.

---
# RESTful APIs

- Uma API deve ser útil para programadores.
- O uso deve ser previsível e padronizado.
- Padrão REST + JSON.
- Documentação!

---
# Boas práticas

- Endpoints representam recursos.
- Métodos HTTP representam ações.
- Serialização em JSON.
- Códigos de status HTTP corretos.
- Filtragem, paginação e ordenação.
- Compatibilidade reversa (*backward compatibility*).
- Versionamento.

---
<style scoped>
table {
  font-size: 22px;
}
</style>

# Endpoints: substantivos, não verbos

| Evite                     | Prefira                  |
|---------------------------|--------------------------|
| `GET /getAlbuns`          | `GET /albuns/`           |
| `POST /criarAlbum`        | `POST /albuns/`          |
| `POST /deletarAlbum?id=3` | `DELETE /albuns/3/`      |
| `GET /albunsDoArtista/1`  | `GET /albuns/?artista=1` |

- Recursos no plural.
- A ação fica no método HTTP, não na URL.

---
<style scoped>
table {
  font-size: 22px;
}
</style>

# Respostas do Serviço

| Situação                     | Status                      |
|------------------------------|-----------------------------|
| Leitura com sucesso          | `200 OK`                    |
| Recurso criado               | `201 Created`               |
| Recurso removido             | `204 No Content`            |
| Dados inválidos              | `400 Bad Request`           |
| Sem autenticação             | `401 Unauthorized`          |
| Sem permissão                | `403 Forbidden`             |
| Recurso inexistente          | `404 Not Found`             |
| Erro no servidor             | `500 Internal Server Error` |

---
# Filtragem, Paginação e Ordenação

- Feitas com parâmetros na *query string*:

```
GET /albuns/?artista=1
GET /albuns/?search=rock
GET /albuns/?ordering=-ano
GET /albuns/?page=2
```

- Evita enviar milhares de registros de uma vez.
- O cliente pede só o que precisa.

---
# Versionamento

- Clientes antigos continuam usando a API depois de mudanças.
- Mudanças que quebram compatibilidade geram nova versão:

```
/api/v1/albuns/
/api/v2/albuns/
```

- Adicionar campos: geralmente seguro.
- Remover ou renomear campos: nova versão.

---
# Django REST Framework

- [Django REST Framework](https://www.django-rest-framework.org/) (DRF)
- Extensão do Django para criar APIs REST.
- Reaproveita ORM, *admin*, autenticação, etc.
- Interface navegável (*browsable API*).
- Pode ser adicionado a um projeto Django existente.
- Alternativas: Flask, FastAPI, Express (Node.js).

---
# Estrutura de um Projeto DRF

- `models.py`: estrutura dos dados.
- `serializers.py`: conversão Model ⇄ JSON.
- `views.py`: lógica de cada endpoint.
- `urls.py`: rotas.

```sh
pip install django djangorestframework
django-admin startproject config .
python manage.py startapp api
```

- Adicione `rest_framework` e `api` ao `INSTALLED_APPS`.

---
# Models

```py
from django.db import models

class Artista(models.Model):
    nome = models.CharField(max_length=100)
    local = models.CharField(max_length=100)
    ano_criacao = models.IntegerField()

class Album(models.Model):
    artista = models.ForeignKey(Artista, on_delete=models.CASCADE)
    nome = models.CharField(max_length=100)
    ano = models.IntegerField()
```

```sh
python manage.py makemigrations
python manage.py migrate
```

---
# *Serializers*

- Convertem objetos Python em JSON e vice-versa.
- Validam os dados recebidos do cliente.
- `ModelSerializer` gera os campos a partir do Model.

```py
from rest_framework import serializers
from .models import Artista, Album

class ArtistaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Artista
        fields = '__all__'

class AlbumSerializer(serializers.ModelSerializer):
    class Meta:
        model = Album
        fields = ['id', 'nome', 'ano', 'artista']
```

---
# Validação

- Métodos `validate_<campo>` validam campos específicos.

```py
class AlbumSerializer(serializers.ModelSerializer):
    class Meta:
        model = Album
        fields = '__all__'

    def validate_ano(self, valor):
        if valor < 1900:
            raise serializers.ValidationError('Ano inválido.')
        return valor
```

- Dados inválidos: o DRF responde `400` com os erros em JSON.

```json
{ "ano": ["Ano inválido."] }
```

---
# *Serializer* na Prática

```py
>>> album = Album.objects.first()
>>> AlbumSerializer(album).data
{'id': 1, 'nome': 'Da Lama ao Caos', 'ano': 1994, 'artista': 1}

>>> dados = {'nome': 'X', 'ano': 1800, 'artista': 1}
>>> s = AlbumSerializer(data=dados)
>>> s.is_valid()
False
>>> s.errors
{'ano': [ErrorDetail(string='Ano inválido.', ...)]}
```

- Teste no `python manage.py shell`.

---
# *ViewSets*

- Agrupam todas as ações de um recurso em uma classe.
- `ModelViewSet` implementa o CRUD completo.

```py
from rest_framework import viewsets
from .models import Artista, Album
from .serializers import ArtistaSerializer, AlbumSerializer

class ArtistaViewSet(viewsets.ModelViewSet):
    queryset = Artista.objects.all()
    serializer_class = ArtistaSerializer

class AlbumViewSet(viewsets.ModelViewSet):
    queryset = Album.objects.all()
    serializer_class = AlbumSerializer
```

---
# *Routers*

- Geram as URLs a partir dos *ViewSets*.

```py
from django.contrib import admin
from django.urls import path, include
from rest_framework import routers
from api import views

router = routers.DefaultRouter()
router.register(r'artistas', views.ArtistaViewSet)
router.register(r'albuns', views.AlbumViewSet)

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/v1/', include(router.urls)),
]
```

---
<style scoped>
table {
  font-size: 22px;
}
</style>

# Rotas Geradas

| Método | Endpoint                | Ação do *ViewSet* |
|--------|-------------------------|-------------------|
| GET    | `/api/v1/albuns/`       | `list`            |
| POST   | `/api/v1/albuns/`       | `create`          |
| GET    | `/api/v1/albuns/<id>/`  | `retrieve`        |
| PUT    | `/api/v1/albuns/<id>/`  | `update`          |
| PATCH  | `/api/v1/albuns/<id>/`  | `partial_update`  |
| DELETE | `/api/v1/albuns/<id>/`  | `destroy`         |

- Os status (`201`, `204`, `404`...) já são retornados automaticamente.

---
# *Browsable API*

- Acesse http://127.0.0.1:8000/api/v1/ no navegador.
- Lista os endpoints disponíveis.
- Formulários para testar `POST`, `PUT` e `DELETE`.
- Docstrings dos *ViewSets* aparecem como documentação.

```sh
python manage.py runserver
```

---
# Paginação

- Configurada globalmente no `settings.py`:

```py
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS':
        'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10,
}
```

```json
{
  "count": 42,
  "next": "http://127.0.0.1:8000/api/v1/albuns/?page=2",
  "previous": null,
  "results": [ ... ]
}
```

---
<style scoped>section { font-size: 26px; }</style>

# Filtragem, Busca e Ordenação

- `pip install django-filter` e adicione `django_filters` ao `INSTALLED_APPS`.

```py
from django_filters.rest_framework import DjangoFilterBackend
from rest_framework import filters, viewsets

class AlbumViewSet(viewsets.ModelViewSet):
    queryset = Album.objects.all()
    serializer_class = AlbumSerializer
    filter_backends = [DjangoFilterBackend,
                       filters.SearchFilter,
                       filters.OrderingFilter]
    filterset_fields = ['artista', 'ano']
    search_fields = ['nome']
    ordering_fields = ['nome', 'ano']
```

- `/albuns/?artista=1`, `/albuns/?search=lama`, `/albuns/?ordering=-ano`

---
<style scoped>section { font-size: 24px; }</style>

# CORS

- O navegador bloqueia requisições JS para outra origem (domínio/porta).
- Cliente em `localhost:5173`, API em `localhost:8000`: bloqueado.
- O servidor precisa liberar com cabeçalhos CORS.
- `pip install django-cors-headers`

```py
INSTALLED_APPS = [..., 'corsheaders']

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    ...
]

CORS_ALLOWED_ORIGINS = ['http://localhost:5173']
```

---
# Consumindo o Serviço

```js
const BASE = 'http://127.0.0.1:8000/api/v1'

const resp = await fetch(`${BASE}/albuns/`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ nome: 'Afrociberdelia', ano: 1996, artista: 1 }),
})

console.log(resp.status)       // 201
console.log(await resp.json()) // { id: 2, nome: ... }
```

- Mesmo padrão das aulas 11 e 14: a API é igual a qualquer outra.

---
# <!-- fit --> [Tutorial](https://dvcirilo-ifrn.github.io/pos/tutoriais/tutorial-drf/)

---
# Tarefa

- Implemente o serviço do tutorial.
- Implemente um API *Wrapper* para o serviço em JS.
- Com o *wrapper*, implemente um cliente JS (React ou Vanilla).
- O cliente deve usar todas as funcionalidades do serviço.

---
# Referências

- https://www.django-rest-framework.org/tutorial/quickstart/
- https://www.django-rest-framework.org/api-guide/viewsets/
- https://www.django-rest-framework.org/api-guide/filtering/
- https://github.com/adamchainz/django-cors-headers
- https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/

---

# <!--fit--> Dúvidas? 🤔
