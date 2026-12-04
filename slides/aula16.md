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
- Exceção: ações que mudam estado, como `POST /pedidos/3/cancelar/`.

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
- `permissions.py`: quem pode fazer o quê.
- `filters.py`: filtros personalizados.
- `urls.py`: rotas.

---
# Instalação

```sh
pip install django djangorestframework \
    djangorestframework-simplejwt django-filter \
    django-cors-headers drf-spectacular Pillow
pip freeze > requirements.txt

django-admin startproject config .
python manage.py startapp api
```

```py
INSTALLED_APPS = [
    ...,
    'rest_framework',
    'django_filters',
    'corsheaders',
    'drf_spectacular',
    'api',
]
```

---
<style scoped>pre { font-size: 17px; }</style>

# Configuração Global

- Tudo em um só lugar no `settings.py`:

```py
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
        'rest_framework.authentication.SessionAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_PAGINATION_CLASS':
        'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10,
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
        'rest_framework.filters.SearchFilter',
        'rest_framework.filters.OrderingFilter',
    ],
    'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
}
```

---
# Configuração Global

- `SessionAuthentication`: permite usar a *browsable API* logado pelo admin.
- `IsAuthenticated` como padrão: o que não for liberado explicitamente exige login.
- Fuso horário correto para datas e prazos:

```py
LANGUAGE_CODE = 'pt-br'
TIME_ZONE = 'America/Fortaleza'
USE_TZ = True
```

---
<style scoped>pre { font-size: 17px; }</style>

# Models

```py
from django.contrib.auth.models import User
from django.db import models

class Artista(models.Model):
    nome = models.CharField(max_length=100)
    local = models.CharField(max_length=100)
    ano_criacao = models.IntegerField()
    contato = models.EmailField(blank=True)

    def __str__(self):
        return self.nome

class Album(models.Model):
    artista = models.ForeignKey(Artista, on_delete=models.PROTECT,
                                related_name='albuns')
    nome = models.CharField(max_length=100)
    ano = models.IntegerField()
    capa = models.ImageField(upload_to='capas/', blank=True)
    favoritos = models.ManyToManyField(User, blank=True,
                                       related_name='albuns_favoritos')
```

---
# `related_name` e `on_delete`

- `related_name`: nome do caminho inverso.
    - `artista.albuns.all()` em vez de `artista.album_set.all()`.
- `on_delete`: o que acontece ao excluir o "pai":
    - `CASCADE`: exclui os filhos junto.
    - `PROTECT`: impede a exclusão (gera `ProtectedError`).
    - `SET_NULL`: deixa o campo vazio (exige `null=True`).
- Use `PROTECT` quando apagar o pai destruiria histórico (ex.: livro com empréstimos).

---
<style scoped>pre { font-size: 17px; }</style>

# Escolhas (*choices*)

```py
class Sugestao(models.Model):
    class Status(models.TextChoices):
        PENDENTE = 'pendente', 'Pendente'
        APROVADA = 'aprovada', 'Aprovada'
        RECUSADA = 'recusada', 'Recusada'

    usuario = models.ForeignKey(User, on_delete=models.CASCADE,
                                related_name='sugestoes')
    artista = models.CharField(max_length=100)
    album = models.CharField(max_length=100)
    status = models.CharField(max_length=10, choices=Status.choices,
                              default=Status.PENDENTE)
    motivo = models.TextField(blank=True)
    criada_em = models.DateTimeField(auto_now_add=True)
```

- No código: `Sugestao.Status.PENDENTE`. No JSON: `"pendente"`.
- Valor fora das opções: **400** automático.

---
<style scoped>pre { font-size: 17px; }</style>

# Restrições

```py
class Avaliacao(models.Model):
    album = models.ForeignKey(Album, on_delete=models.CASCADE,
                              related_name='avaliacoes')
    usuario = models.ForeignKey(User, on_delete=models.CASCADE)
    nota = models.IntegerField(validators=[MinValueValidator(1),
                                           MaxValueValidator(5)])
    comentario = models.TextField(blank=True)
    criada_em = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=['album', 'usuario'],
                                    name='uma_avaliacao_por_usuario'),
        ]
```

- Garantia no banco: uma avaliação por usuário e álbum.
- `from django.core.validators import MinValueValidator, MaxValueValidator`

---
# Propriedades

- Valores derivados de outros campos, sem coluna no banco:

```py
from django.utils import timezone

class Emprestimo(models.Model):
    ...
    @property
    def atrasado(self):
        return (self.status == 'retirado'
                and timezone.localdate() > self.prazo)
```

- O *serializer* lê como um campo comum.
- Não dá para filtrar nem ordenar por uma `@property`: para isso, use `annotate` (adiante).

---
# Datas

```py
from datetime import timedelta
from django.utils import timezone

agora = timezone.now()          # data e hora (com fuso)
hoje = timezone.localdate()     # só a data
prazo = hoje + timedelta(days=14)
limite = agora - timedelta(hours=1)

Sugestao.objects.filter(criada_em__date=hoje)
Sugestao.objects.filter(criada_em__gte=limite)
```

- Nunca use `datetime.now()` com `USE_TZ = True`.
- No JSON, datas vão no formato ISO 8601: `"2026-12-04T14:30:00-03:00"`.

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
        fields = ['id', 'nome', 'ano', 'artista', 'capa']
```

---
# *Serializer* na Prática

```py
>>> album = Album.objects.first()
>>> AlbumSerializer(album).data
{'id': 1, 'nome': 'Da Lama ao Caos', 'ano': 1994, 'artista': 1, ...}

>>> dados = {'nome': 'X', 'ano': 1800, 'artista': 1}
>>> s = AlbumSerializer(data=dados)
>>> s.is_valid()
False
>>> s.errors
{'ano': [ErrorDetail(string='Ano inválido.', ...)]}
```

- Teste no `python manage.py shell`.

---
# Campos Somente Leitura

```py
class SugestaoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Sugestao
        fields = ['id', 'usuario', 'artista', 'album',
                  'status', 'motivo', 'criada_em']
        read_only_fields = ['usuario', 'status',
                            'motivo', 'criada_em']
```

- Aparecem na resposta, mas são ignorados se o cliente enviar.
- `status` nunca muda por `PUT`/`PATCH`: só pelas ações (adiante).
- `usuario` vem do token, nunca do cliente.

---
# Validação de Campo

- Métodos `validate_<campo>` validam campos específicos.

```py
class AlbumSerializer(serializers.ModelSerializer):
    ...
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
<style scoped>pre { font-size: 17px; }</style>

# Validação Entre Campos

- `validate(self, dados)` recebe todos os campos já validados.

```py
def validate(self, dados):
    # no PATCH, o campo pode não vir: use o valor atual
    artista = dados.get('artista', getattr(self.instance, 'artista', None))
    ano = dados.get('ano', getattr(self.instance, 'ano', None))

    if artista and ano and ano < artista.ano_criacao:
        raise serializers.ValidationError(
            {'ano': 'Anterior à criação do artista.'})
    return dados
```

- Com dicionário: erro no campo. Com texto: erro em `non_field_errors`.
- `self.instance` é `None` na criação.

---
<style scoped>pre { font-size: 17px; }</style>

# Validação com o Usuário Logado

- A *view* passa o `request` no `context` do *serializer*.

```py
class SugestaoSerializer(serializers.ModelSerializer):
    ...
    def validate(self, dados):
        usuario = self.context['request'].user
        pendentes = Sugestao.objects.filter(
            usuario=usuario, status=Sugestao.Status.PENDENTE)

        if self.instance is None and pendentes.count() >= 3:
            raise serializers.ValidationError(
                'Você já tem 3 sugestões pendentes.')
        return dados
```

- Regras como limites, repetição e conflito de horário ficam aqui.

---
<style scoped>pre { font-size: 17px; }</style>

# Campos de Relações

- Mostrar dados do objeto relacionado sem outra requisição:

```py
class AlbumSerializer(serializers.ModelSerializer):
    artista_nome = serializers.CharField(source='artista.nome',
                                         read_only=True)
    class Meta:
        model = Album
        fields = ['id', 'nome', 'ano', 'artista', 'artista_nome', 'capa']
```

```json
{ "id": 1, "nome": "Da Lama ao Caos", "artista": 1,
  "artista_nome": "Chico Science & Nação Zumbi" }
```

- Na *view*: `Album.objects.select_related('artista')` evita uma consulta por item.

---
<style scoped>pre { font-size: 17px; }</style>

# *Serializers* Aninhados (leitura)

```py
class AlbumDetalheSerializer(serializers.ModelSerializer):
    artista = ArtistaSerializer(read_only=True)
    artista_id = serializers.PrimaryKeyRelatedField(
        queryset=Artista.objects.all(), source='artista',
        write_only=True)

    class Meta:
        model = Album
        fields = ['id', 'nome', 'ano', 'artista', 'artista_id']
```

- Resposta com o objeto completo: `"artista": {"id": 1, "nome": ...}`.
- Envio só com o id: `{"artista_id": 1}`.

---
<style scoped>pre { font-size: 17px; }</style>

# *Serializers* Aninhados (escrita)

- Criar o álbum e as músicas em **uma** requisição:

```py
class MusicaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Musica
        fields = ['id', 'nome', 'segundos']

class AlbumComMusicasSerializer(serializers.ModelSerializer):
    musicas = MusicaSerializer(many=True)

    class Meta:
        model = Album
        fields = ['id', 'nome', 'ano', 'artista', 'musicas']

    def validate_musicas(self, valor):
        if not valor:
            raise serializers.ValidationError('Informe as músicas.')
        return valor
```

---
# *Serializers* Aninhados (escrita)

- O `create` padrão não sabe salvar listas aninhadas: sobrescreva.

```py
from django.db import transaction

class AlbumComMusicasSerializer(serializers.ModelSerializer):
    ...
    @transaction.atomic
    def create(self, dados):
        musicas = dados.pop('musicas')
        album = Album.objects.create(**dados)
        for musica in musicas:
            Musica.objects.create(album=album, **musica)
        return album
```

- `transaction.atomic`: se uma música falhar, nada é salvo.

---
<style scoped>section { font-size: 24px; }</style>

# *Serializers* Aninhados (escrita)

```json
POST /api/albuns/
{
  "nome": "Afrociberdelia",
  "ano": 1996,
  "artista": 1,
  "musicas": [
    { "nome": "Mateus Enter", "segundos": 74 },
    { "nome": "Maracatu Atômico", "segundos": 285 }
  ]
}
```

- `musicas` precisa de `related_name='musicas'` no `ForeignKey` de `Musica`.
- Para editar os itens, sobrescreva também o `update`.

---
<style scoped>pre { font-size: 17px; }</style>

# Campos Calculados

- `SerializerMethodField`: valor calculado em Python para cada objeto.

```py
class AlbumSerializer(serializers.ModelSerializer):
    favoritado = serializers.SerializerMethodField()

    class Meta:
        model = Album
        fields = ['id', 'nome', 'favoritado']

    def get_favoritado(self, obj):
        usuario = self.context['request'].user
        return (usuario.is_authenticated
                and obj.favoritos.filter(pk=usuario.pk).exists())
```

- Sempre somente leitura.
- Útil para valores que dependem do usuário logado.

---
<style scoped>pre { font-size: 17px; }</style>

# Campos Calculados no Banco

- `annotate`: o banco calcula, e o resultado pode ser filtrado e ordenado.

```py
from django.db.models import Avg, Count

class AlbumViewSet(viewsets.ModelViewSet):
    serializer_class = AlbumSerializer
    ordering_fields = ['nome', 'nota_media']

    def get_queryset(self):
        return Album.objects.annotate(
            nota_media=Avg('avaliacoes__nota'),
            total_avaliacoes=Count('avaliacoes', distinct=True),
        )
```

```py
class AlbumSerializer(serializers.ModelSerializer):
    nota_media = serializers.FloatField(read_only=True)
    total_avaliacoes = serializers.IntegerField(read_only=True)
```

---
<style scoped>pre { font-size: 17px; }</style>

# Escondendo Campos

- `to_representation`: ajusta o JSON final de cada objeto.

```py
class ArtistaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Artista
        fields = '__all__'

    def to_representation(self, obj):
        dados = super().to_representation(obj)
        if not self.context['request'].user.is_staff:
            dados['contato'] = None
        return dados
```

- Ex.: endereço só para visita confirmada, conteúdo só para matriculados.

---
# *Serializer* por Ação

- Um *ViewSet* pode usar *serializers* diferentes:

```py
class AlbumViewSet(viewsets.ModelViewSet):
    def get_serializer_class(self):
        if self.action == 'create':
            return AlbumComMusicasSerializer
        if self.action == 'retrieve':
            return AlbumDetalheSerializer
        return AlbumSerializer
```

- `self.action`: `list`, `retrieve`, `create`, `update`, `partial_update`, `destroy` ou o nome de uma ação customizada.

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
<style scoped>pre { font-size: 17px; }</style>

# *Routers*

- Geram as URLs a partir dos *ViewSets*.

```py
from django.contrib import admin
from django.urls import path, include
from rest_framework import routers
from api import views

router = routers.DefaultRouter()
router.register(r'artistas', views.ArtistaViewSet)
router.register(r'albuns', views.AlbumViewSet, basename='album')
router.register(r'sugestoes', views.SugestaoViewSet, basename='sugestao')

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include(router.urls)),
]
```

- `basename` é obrigatório quando o *ViewSet* usa `get_queryset` em vez do atributo `queryset`.

---
<style scoped>
table {
  font-size: 22px;
}
</style>

# Rotas Geradas

| Método | Endpoint             | Ação do *ViewSet* |
|--------|----------------------|-------------------|
| GET    | `/api/albuns/`       | `list`            |
| POST   | `/api/albuns/`       | `create`          |
| GET    | `/api/albuns/<id>/`  | `retrieve`        |
| PUT    | `/api/albuns/<id>/`  | `update`          |
| PATCH  | `/api/albuns/<id>/`  | `partial_update`  |
| DELETE | `/api/albuns/<id>/`  | `destroy`         |

- Os status (`201`, `204`, `404`...) já são retornados automaticamente.

---
<style scoped>section { font-size: 24px; }</style>

# Rotas por *slug*

- URLs com texto em vez de id: `/api/artistas/nacao-zumbi/`

```py
from django.utils.text import slugify

class Artista(models.Model):
    slug = models.SlugField(unique=True, blank=True)

    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.nome)
        super().save(*args, **kwargs)
```

```py
class ArtistaViewSet(viewsets.ModelViewSet):
    lookup_field = 'slug'
```

- Nas ações customizadas, o parâmetro passa a ser `slug=None`.

---
# *Browsable API*

- Acesse http://127.0.0.1:8000/api/ no navegador.
- Lista os endpoints disponíveis.
- Formulários para testar `POST`, `PUT` e `DELETE`.
- Docstrings dos *ViewSets* aparecem como documentação.
- Para testar endpoints com login, entre pelo `/admin/` antes.

```sh
python manage.py runserver
```

---
<style scoped>section { font-size: 24px; }</style>

# Autenticação JWT

- `djangorestframework-simplejwt` gera e valida os tokens.
- Mesmo fluxo visto nas aulas 13 e 15:
    - Login retorna `access` e `refresh`.
    - `Authorization: Bearer <access>` em cada requisição.
    - Quando o `access` expira (**401**), o `refresh` gera um novo.

```py
from datetime import timedelta

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=30),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=1),
}
```

---
<style scoped>pre { font-size: 17px; }</style>

# Rotas de Autenticação

```py
from rest_framework_simplejwt.views import (
    TokenObtainPairView, TokenRefreshView)

urlpatterns = [
    ...
    path('api/auth/login/', TokenObtainPairView.as_view()),
    path('api/auth/renovar/', TokenRefreshView.as_view()),
    path('api/auth/cadastro/', views.CadastroView.as_view()),
    path('api/auth/eu/', views.EuView.as_view()),
    path('api/auth/alterar-senha/', views.AlterarSenhaView.as_view()),
]
```

```json
POST /api/auth/login/
{ "username": "ana@email.com", "password": "umaSenhaForte123" }

{ "access": "eyJhbGciOi...", "refresh": "eyJhbGciOi..." }
```

---
<style scoped>pre { font-size: 16px; }</style>

# Cadastro

```py
from django.contrib.auth.password_validation import validate_password

class CadastroSerializer(serializers.Serializer):
    nome = serializers.CharField(source='first_name', max_length=150)
    email = serializers.EmailField()
    senha = serializers.CharField(write_only=True)

    def validate_email(self, valor):
        if User.objects.filter(username=valor).exists():
            raise serializers.ValidationError('E-mail já cadastrado.')
        return valor

    def validate_senha(self, valor):
        validate_password(valor)
        return valor

    def create(self, dados):
        return User.objects.create_user(
            username=dados['email'], email=dados['email'],
            password=dados['senha'], first_name=dados['first_name'])
```

- `create_user` guarda o *hash* da senha, nunca o texto.

---
# Cadastro

- Views genéricas: só o necessário para um endpoint.

```py
from rest_framework import generics
from rest_framework.permissions import AllowAny

class CadastroView(generics.CreateAPIView):
    serializer_class = CadastroSerializer
    permission_classes = [AllowAny]
```

- `AllowAny` libera o endpoint do `IsAuthenticated` global.
- Responde **201** com `nome` e `email`, ou **400** com os erros por campo.

---
<style scoped>pre { font-size: 17px; }</style>

# Usuário Logado

```py
class EuSerializer(serializers.ModelSerializer):
    nome = serializers.CharField(source='first_name')

    class Meta:
        model = User
        fields = ['id', 'nome', 'email', 'is_staff']
        read_only_fields = ['id', 'email', 'is_staff']

class EuView(generics.RetrieveUpdateAPIView):
    serializer_class = EuSerializer

    def get_object(self):
        return self.request.user
```

- `GET /api/auth/eu/`: dados de quem está logado.
- `PATCH /api/auth/eu/`: altera o nome.
- `is_staff` diz ao cliente se mostra as telas de administrador.

---
<style scoped>pre { font-size: 16px; }</style>

# Alterar Senha

```py
class AlterarSenhaSerializer(serializers.Serializer):
    senha_atual = serializers.CharField()
    nova_senha = serializers.CharField()

    def validate_senha_atual(self, valor):
        if not self.context['request'].user.check_password(valor):
            raise serializers.ValidationError('Senha atual incorreta.')
        return valor

    def validate_nova_senha(self, valor):
        validate_password(valor, self.context['request'].user)
        return valor

class AlterarSenhaView(APIView):
    def post(self, request):
        s = AlterarSenhaSerializer(data=request.data,
                                   context={'request': request})
        s.is_valid(raise_exception=True)
        request.user.set_password(s.validated_data['nova_senha'])
        request.user.save()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

---
# Administrador

- Usuário com `is_staff = True`.
- Criado com `python manage.py createsuperuser` ou pelo `/admin/`.
- O cadastro da API nunca cria administradores.
- Nas *views*: `request.user.is_staff`.
- No cliente: `is_staff` de `/auth/eu/` escolhe menus e botões.

---
# Permissões

- Decidem se a requisição pode continuar (senão, **401** ou **403**).
- Prontas no DRF:
    - `AllowAny`: qualquer um.
    - `IsAuthenticated`: só logados.
    - `IsAuthenticatedOrReadOnly`: leitura livre, escrita só logados.
    - `IsAdminUser`: só `is_staff`.
- Por *view*: `permission_classes = [...]`.
- Todas da lista precisam permitir.

---
# Permissão Personalizada

- Catálogo: leitura pública, escrita só do administrador.

```py
# api/permissions.py
from rest_framework.permissions import BasePermission, SAFE_METHODS

class SomenteAdminEscreve(BasePermission):
    def has_permission(self, request, view):
        if request.method in SAFE_METHODS:  # GET, HEAD, OPTIONS
            return True
        return request.user.is_staff
```

```py
class AlbumViewSet(viewsets.ModelViewSet):
    permission_classes = [SomenteAdminEscreve]
```

---
<style scoped>pre { font-size: 17px; }</style>

# Permissão de Objeto

- Decide sobre **um** objeto: só o autor edita.

```py
class SomenteAutorEdita(BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        return obj.usuario == request.user
```

```py
class SugestaoViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated, SomenteAutorEdita]
```

- Só é verificada em rotas com id (`retrieve`, `update`, `destroy`, ações com `detail=True`), dentro do `get_object()`.
- Na listagem, quem filtra é o `get_queryset`.

---
<style scoped>pre { font-size: 17px; }</style>

# Cada Um Vê o Seu

```py
class SugestaoViewSet(viewsets.ModelViewSet):
    serializer_class = SugestaoSerializer

    def get_queryset(self):
        qs = Sugestao.objects.select_related('usuario')
        if not self.request.user.is_staff:
            qs = qs.filter(usuario=self.request.user)
        return qs

    def perform_create(self, serializer):
        serializer.save(usuario=self.request.user)
```

- O usuário comum só lista e acessa os próprios registros (os outros dão **404**).
- O dono é sempre o usuário do token, nunca um campo enviado.

---
# Permissões por Ação

```py
class SugestaoViewSet(viewsets.ModelViewSet):
    def get_permissions(self):
        if self.action in ['update', 'partial_update', 'destroy']:
            return [IsAuthenticated(), SomenteAutorEdita()]
        return [IsAuthenticated()]
```

- Retorna **instâncias** (com parênteses), não classes.
- Nas ações customizadas, use o parâmetro `permission_classes` do `@action`.

---
<style scoped>pre { font-size: 17px; }</style>

# Exclusão Protegida

- `PROTECT` gera `ProtectedError`, que viraria **500**.

```py
from django.db.models import ProtectedError
from rest_framework.exceptions import ValidationError

class ArtistaViewSet(viewsets.ModelViewSet):
    ...
    def perform_destroy(self, instance):
        try:
            instance.delete()
        except ProtectedError:
            raise ValidationError(
                {'detail': 'Este artista possui álbuns.'})
```

- O cliente recebe **400** com `{"detail": "Este artista possui álbuns."}`.
- Alternativa comum: campo `ativo` em vez de excluir.

---
# Ações Customizadas

- Endpoints além do CRUD: `POST /api/sugestoes/3/aprovar/`
- `@action` no *ViewSet*; o *router* cria a rota.
- `detail=True`: age sobre um objeto (`/sugestoes/<id>/aprovar/`).
- `detail=False`: age sobre a coleção (`/sugestoes/pendentes/`).
- `methods`: métodos HTTP aceitos (padrão: só `GET`).
- `url_path`: nome na URL, quando tem hífen (`url_path='mais-pedidos'`).

---
<style scoped>pre { font-size: 17px; }</style>

# Mudança de Status

```py
from rest_framework.decorators import action
from rest_framework.permissions import IsAdminUser

class SugestaoViewSet(viewsets.ModelViewSet):
    ...
    @action(detail=True, methods=['post'],
            permission_classes=[IsAdminUser])
    def aprovar(self, request, pk=None):
        sugestao = self.get_object()
        if sugestao.status != Sugestao.Status.PENDENTE:
            raise ValidationError(
                {'detail': 'Só sugestões pendentes podem ser aprovadas.'})
        sugestao.status = Sugestao.Status.APROVADA
        sugestao.save()
        return Response(self.get_serializer(sugestao).data)
```

- Cada transição do ciclo de vida vira uma ação.
- Transição inválida: **400** com `detail`.

---
<style scoped>pre { font-size: 17px; }</style>

# Ação com Dados

- O corpo da requisição está em `request.data`.

```py
@action(detail=True, methods=['post'],
        permission_classes=[IsAdminUser])
def recusar(self, request, pk=None):
    sugestao = self.get_object()
    motivo = request.data.get('motivo', '').strip()
    if not motivo:
        raise ValidationError({'motivo': ['Informe o motivo.']})
    if sugestao.status != Sugestao.Status.PENDENTE:
        raise ValidationError({'detail': 'Sugestão já analisada.'})
    sugestao.status = Sugestao.Status.RECUSADA
    sugestao.motivo = motivo
    sugestao.save()
    return Response(self.get_serializer(sugestao).data)
```

- Com vários campos, use um *serializer* próprio para validar.

---
<style scoped>pre { font-size: 17px; }</style>

# Várias Alterações Juntas

- `transaction.atomic`: ou tudo é salvo, ou nada.

```py
from django.db import transaction

@action(detail=True, methods=['post'],
        permission_classes=[IsAdminUser])
def aprovar(self, request, pk=None):
    sugestao = self.get_object()
    ...
    with transaction.atomic():
        sugestao.status = Sugestao.Status.APROVADA
        sugestao.save()
        Sugestao.objects.filter(
            album__iexact=sugestao.album,
            status=Sugestao.Status.PENDENTE,
        ).update(status=Sugestao.Status.RECUSADA,
                 motivo='Álbum já sugerido.')
    return Response(self.get_serializer(sugestao).data)
```

---
<style scoped>pre { font-size: 17px; }</style>

# Ação Sobre a Coleção

```py
@action(detail=False, permission_classes=[IsAuthenticated])
def favoritos(self, request):
    qs = self.get_queryset().filter(favoritos=request.user)
    page = self.paginate_queryset(qs)
    serializer = self.get_serializer(page, many=True)
    return self.get_paginated_response(serializer.data)
```

- `GET /api/albuns/favoritos/`
- `paginate_queryset` e `get_paginated_response` mantêm a paginação.
- Ex.: `/minhas/`, `/certificado/`, `/painel/`.

---
<style scoped>pre { font-size: 17px; }</style>

# Mesma Ação, Vários Métodos

```py
@action(detail=True, methods=['post', 'delete'],
        permission_classes=[IsAuthenticated])
def favoritar(self, request, pk=None):
    album = self.get_object()
    if request.method == 'POST':
        album.favoritos.add(request.user)
    else:
        album.favoritos.remove(request.user)
    return Response(status=status.HTTP_204_NO_CONTENT)
```

- `POST /api/albuns/3/favoritar/`: favorita.
- `DELETE /api/albuns/3/favoritar/`: desfavorita.

---
<style scoped>pre { font-size: 16px; }</style>

# Sub-recursos

- `GET` e `POST /api/albuns/3/avaliacoes/`

```py
@action(detail=True, methods=['get', 'post'],
        permission_classes=[IsAuthenticatedOrReadOnly])
def avaliacoes(self, request, pk=None):
    album = self.get_object()
    if request.method == 'POST':
        serializer = AvaliacaoSerializer(
            data=request.data,
            context={'request': request, 'album': album})
        serializer.is_valid(raise_exception=True)
        serializer.save(album=album, usuario=request.user)
        return Response(serializer.data, status=status.HTTP_201_CREATED)

    page = self.paginate_queryset(album.avaliacoes.all())
    serializer = AvaliacaoSerializer(page, many=True,
                                     context={'request': request})
    return self.get_paginated_response(serializer.data)
```

- Alternativa: pacote [drf-nested-routers](https://github.com/alanjds/drf-nested-routers).

---
<style scoped>pre { font-size: 17px; }</style>

# Unicidade com o Usuário

- `usuario` vem do token: o DRF não valida a `UniqueConstraint` sozinho, e a repetição viraria **500**.

```py
class AvaliacaoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Avaliacao
        fields = ['id', 'nota', 'comentario', 'criada_em']

    def validate(self, dados):
        usuario = self.context['request'].user
        album = self.context['album']
        if Avaliacao.objects.filter(album=album,
                                    usuario=usuario).exists():
            raise serializers.ValidationError(
                'Você já avaliou este álbum.')
        return dados
```

---
# Paginação

- Configurada globalmente (`PAGE_SIZE`):

```json
{
  "count": 42,
  "next": "http://127.0.0.1:8000/api/albuns/?page=2",
  "previous": null,
  "results": [ ... ]
}
```

- Sem paginação em uma *view* (ex.: listas curtas para formulários):

```py
class ArtistaViewSet(viewsets.ModelViewSet):
    pagination_class = None
```

---
# Filtragem, Busca e Ordenação

- Com os *backends* globais, basta declarar os campos:

```py
class AlbumViewSet(viewsets.ModelViewSet):
    ...
    filterset_fields = ['artista', 'ano']
    search_fields = ['nome', 'artista__nome']
    ordering_fields = ['nome', 'ano', 'nota_media']
    ordering = ['nome']  # ordem padrão
```

- `/albuns/?artista=1`
- `/albuns/?search=lama`
- `/albuns/?ordering=-ano`
- `__` percorre relações: `artista__nome`.

---
<style scoped>pre { font-size: 17px; }</style>

# `FilterSet` Personalizado

```py
# api/filters.py
import django_filters
from .models import Album

class AlbumFilter(django_filters.FilterSet):
    ano_min = django_filters.NumberFilter(field_name='ano',
                                          lookup_expr='gte')
    ano_max = django_filters.NumberFilter(field_name='ano',
                                          lookup_expr='lte')
    nota_min = django_filters.NumberFilter(field_name='nota_media',
                                           lookup_expr='gte')

    class Meta:
        model = Album
        fields = ['artista']
```

```py
class AlbumViewSet(viewsets.ModelViewSet):
    filterset_class = AlbumFilter
```

- `/albuns/?ano_min=1990&ano_max=1999&nota_min=4`

---
<style scoped>pre { font-size: 17px; }</style>

# Filtros Especiais

```py
class SugestaoFilter(django_filters.FilterSet):
    # ?status=pendente&status=aprovada
    status = django_filters.MultipleChoiceFilter(
        choices=Sugestao.Status.choices)
    # ?data=2026-12-04
    data = django_filters.DateFilter(field_name='criada_em',
                                     lookup_expr='date')
    # ?com_motivo=true
    com_motivo = django_filters.BooleanFilter(method='filtrar_motivo')

    class Meta:
        model = Sugestao
        fields = []

    def filtrar_motivo(self, queryset, name, value):
        if value:
            return queryset.exclude(motivo='')
        return queryset.filter(motivo='')
```

---
<style scoped>pre { font-size: 17px; }</style>

# Agregações

```py
from django.db.models import Avg, Count, Sum
from django.db.models.functions import TruncMonth

# um resultado para a tabela inteira
Avaliacao.objects.aggregate(media=Avg('nota'), total=Count('id'))
# {'media': 4.2, 'total': 37}

# um resultado por item
Artista.objects.annotate(total=Count('albuns')).order_by('-total')[:5]

# agrupado por mês
(Avaliacao.objects
    .annotate(mes=TruncMonth('criada_em'))
    .values('mes')
    .annotate(total=Count('id'))
    .order_by('mes'))
# [{'mes': datetime(2026, 11, 1, 0, 0, ...), 'total': 12}, ...]
```

---
<style scoped>pre { font-size: 17px; }</style>

# Endpoint de Estatísticas

```py
@action(detail=False, permission_classes=[IsAdminUser])
def estatisticas(self, request):
    por_mes = (Avaliacao.objects
        .annotate(mes=TruncMonth('criada_em'))
        .values('mes').annotate(total=Count('id')).order_by('mes'))

    return Response({
        'albuns': Album.objects.count(),
        'nota_media': Avaliacao.objects.aggregate(m=Avg('nota'))['m'],
        'avaliacoes_por_mes': list(por_mes),
    })
```

- `Response` aceita dicionários e listas: não precisa de *serializer*.
- Ex.: painéis, rankings, mais pedidos, progresso de metas.

---
<style scoped>section { font-size: 24px; }</style>

# Upload de Imagens

```py
# settings.py
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

```py
# urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [...]
urlpatterns += static(settings.MEDIA_URL,
                      document_root=settings.MEDIA_ROOT)
```

- `ImageField` exige o `Pillow`.
- O DRF já aceita `multipart/form-data` e retorna a URL completa da imagem.
- Em ações, passe `context={'request': request}` para a URL sair completa.

---
<style scoped>pre { font-size: 17px; }</style>

# Upload de Arquivos

```py
from django.core.validators import FileExtensionValidator

class Curriculo(models.Model):
    arquivo = models.FileField(
        upload_to='curriculos/',
        validators=[FileExtensionValidator(['pdf'])])
```

```py
class CurriculoSerializer(serializers.ModelSerializer):
    ...
    def validate_arquivo(self, valor):
        if valor.size > 2 * 1024 * 1024:
            raise serializers.ValidationError('Máximo de 2 MB.')
        return valor
```

- Adicione `media/` ao `.gitignore` (exceto as imagens de exemplo da *fixture*).

---
# Enviando Arquivos do React

```js
const form = new FormData()
form.append('nome', nome)
form.append('capa', evento.target.files[0])  // <input type="file">

const resp = await fetch(`${API}/albuns/${id}/`, {
  method: 'PATCH',
  headers: { Authorization: `Bearer ${access}` },
  body: form,
})
```

- **Não** defina o `Content-Type`: o navegador monta o `multipart/form-data`.
- Pré-visualização antes de enviar: `URL.createObjectURL(arquivo)`.

---
# CORS

- O navegador bloqueia requisições JS para outra origem (domínio/porta).
- Cliente em `localhost:5173`, API em `localhost:8000`: bloqueado.
- O servidor libera com cabeçalhos CORS:

```py
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # o primeiro
    ...
]

CORS_ALLOWED_ORIGINS = ['http://localhost:5173']
```

---
# Documentação

- `drf-spectacular` gera a documentação OpenAPI (Swagger) a partir dos *ViewSets* e *serializers*.

```py
from drf_spectacular.views import (
    SpectacularAPIView, SpectacularSwaggerView)

urlpatterns = [
    ...
    path('api/schema/', SpectacularAPIView.as_view(), name='schema'),
    path('api/docs/', SpectacularSwaggerView.as_view(url_name='schema')),
]
```

- Em `/api/docs/`: endpoints, campos, filtros e botão **Authorize** para testar com o token.

---
# Admin

```py
from django.contrib import admin
from .models import Artista, Album, Sugestao

@admin.register(Album)
class AlbumAdmin(admin.ModelAdmin):
    list_display = ['nome', 'artista', 'ano']
    list_filter = ['artista']
    search_fields = ['nome']

admin.site.register(Artista)
admin.site.register(Sugestao)
```

- Útil para cadastrar dados de teste e conferir o que a API salvou.

---
# Dados de Exemplo (*fixtures*)

- Cadastre os dados (admin ou API) e exporte:

```sh
python manage.py dumpdata auth.user api --indent 2 \
    -o api/fixtures/dados.json
```

- Em outro computador (ou depois de apagar o banco):

```sh
python manage.py migrate
python manage.py loaddata dados
```

- As senhas vão com *hash*: anote os logins no `README.md`.

---
# Testando a API

- *Browsable API* e Swagger (`/api/docs/`).
- Clientes HTTP: [Bruno](https://www.usebruno.com/), Postman, Insomnia.
- Terminal:

```sh
curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "ana@email.com", "password": "senha123"}'

curl http://127.0.0.1:8000/api/sugestoes/ \
  -H "Authorization: Bearer eyJhbGciOi..."
```

- Teste também o que **não** deve funcionar: outro usuário, sem token, status errado.

---
# Consumindo o Serviço

```js
const API = import.meta.env.VITE_API_URL  // http://127.0.0.1:8000/api

const resp = await fetch(`${API}/albuns/`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${access}`,
  },
  body: JSON.stringify({ nome: 'Afrociberdelia', ano: 1996, artista: 1 }),
})
```

- Login, renovação do token e rotas protegidas: aula 15.
- `VITE_API_URL` no arquivo `.env` do projeto React.

---
<style scoped>pre { font-size: 17px; }</style>

# Erros de Validação no Cliente

```jsx
const [erros, setErros] = useState({})

async function salvar() {
  const resp = await api('/sugestoes/', { method: 'POST', body: ... })
  if (resp.status === 400) {
    setErros(await resp.json())  // { album: ['...'], detail: '...' }
    return
  }
  ...
}

return (
  <form>
    <input name="album" ... />
    {erros.album && <p className="erro">{erros.album[0]}</p>}
    {erros.non_field_errors && <p>{erros.non_field_errors[0]}</p>}
    {erros.detail && <p>{erros.detail}</p>}
  </form>
)
```

---
# Atualização Periódica

- Telas que acompanham mudanças (pedido na cozinha, status do chamado):

```jsx
useEffect(() => {
  carregar()
  const id = setInterval(carregar, 15000)  // a cada 15 s
  return () => clearInterval(id)           // limpa ao sair da tela
}, [])
```

- O *cleanup* do `useEffect` evita requisições depois que a tela fecha.

---
# <!-- fit --> [Tutorial](https://dvcirilo-ifrn.github.io/pos/tutoriais/tutorial-drf/)

---
# Tarefa

- Implemente o serviço do tutorial.
- Implemente um API *Wrapper* para o serviço em JS.
- Com o *wrapper*, implemente um cliente JS (React ou Vanilla).
- O cliente deve usar todas as funcionalidades do serviço.

---
<style scoped>section { font-size: 26px; }</style>

# Projeto Final

- Serviço (Django REST Framework) **e** cliente web (React) para uma das 13 opções do [repositório do projeto](https://github.com/dvcirilo-ifrn/pos-2026-projeto-final).
- Cada especificação traz modelos, regras, endpoints, filtros e telas.
- Autenticação JWT, permissões, ações de status, filtros, upload de imagens e documentação.
- Em dupla (no máximo!), com uma nota para o serviço e outra para o cliente.
- Demonstração na data da entrega, com perguntas sobre a implementação.

---
<style scoped>section { font-size: 24px; }</style>

# Referências

- https://www.django-rest-framework.org/tutorial/quickstart/
- https://www.django-rest-framework.org/api-guide/viewsets/
- https://www.django-rest-framework.org/api-guide/permissions/
- https://www.django-rest-framework.org/api-guide/filtering/
- https://django-filter.readthedocs.io/
- https://django-rest-framework-simplejwt.readthedocs.io/
- https://drf-spectacular.readthedocs.io/
- https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/

---

# <!--fit--> Dúvidas? 🤔
