# Tutorial Django REST Framework

Nesse tutorial criaremos o *Spotifake*, uma API de catálogo musical com artistas, álbuns e músicas. Os usuários se cadastram, avaliam e favoritam álbuns e sugerem novos álbuns, que o administrador aprova ou recusa.

É o mesmo exemplo dos slides da [Aula 16](https://dvcirilo-ifrn.github.io/pos/slides/aula16.html). O tutorial junta tudo em um projeto que funciona do começo ao fim, cobrindo o que os projetos finais precisam: autenticação JWT, permissões, ações de status, *serializers* aninhados, filtros, upload de imagens e documentação.

## O que vamos construir

Todos os endpoints ficam abaixo de `/api/`:

| Método | Endpoint | Quem | Descrição |
|--------|----------|------|-----------|
| POST | `/auth/cadastro/` | Público | cria um usuário |
| POST | `/auth/login/` | Público | retorna os tokens `access` e `refresh` |
| POST | `/auth/renovar/` | Público | retorna um novo `access` |
| GET, PATCH | `/auth/eu/` | Logado | dados do usuário logado |
| POST | `/auth/alterar-senha/` | Logado | troca a senha |
| GET | `/artistas/`, `/albuns/` | Público | listas com busca, filtros e ordenação |
| POST, PATCH, DELETE | `/artistas/`, `/albuns/` | Admin | gerencia o catálogo |
| POST, DELETE | `/albuns/{id}/favoritar/` | Logado | favorita e desfavorita |
| GET | `/albuns/favoritos/` | Logado | álbuns favoritos do usuário |
| GET, POST | `/albuns/{id}/avaliacoes/` | Público (GET), Logado (POST) | avaliações do álbum |
| GET | `/albuns/estatisticas/` | Admin | números do catálogo |
| GET, POST | `/sugestoes/` | Logado | o usuário vê as suas; o admin vê todas |
| PATCH, DELETE | `/sugestoes/{id}/` | Autor | só enquanto pendente |
| POST | `/sugestoes/{id}/aprovar/` | Admin | `pendente` → `aprovada` |
| POST | `/sugestoes/{id}/recusar/` | Admin | `pendente` → `recusada`, com motivo |

## Preparativos

Inicie o projeto criando um diretório (pasta) com o nome do projeto (*spotifake*).

Dentro da pasta, crie um ambiente virtual (venv):
```sh
python -m venv venv
```

Ative o ambiente virtual. No Windows:
```sh
.\venv\Scripts\Activate.ps1
```

No Linux ou macOS:
```sh
source venv/bin/activate
```

Não é necessário entrar na pasta do `venv`, mas se entrar, lembre-se de voltar para a pasta raiz do projeto (*spotifake*).

Com o `venv` ativado, instale os pacotes e salve a lista no `requirements.txt`:
```sh
pip install django djangorestframework djangorestframework-simplejwt django-filter django-cors-headers drf-spectacular Pillow
pip freeze > requirements.txt
```

| Pacote | Para quê |
|--------|----------|
| `djangorestframework` | o DRF |
| `djangorestframework-simplejwt` | autenticação com JWT |
| `django-filter` | filtros pela *query string* |
| `django-cors-headers` | liberar o acesso do cliente React (CORS) |
| `drf-spectacular` | documentação interativa (Swagger) |
| `Pillow` | campos de imagem (`ImageField`) |

Em outro computador, o comando `pip install -r requirements.txt` instala tudo de uma vez.

Inicie um projeto *Django* chamado `config`. Atente ao `.` no final. Essa pasta `config` contém os arquivos básicos gerados pelo *Django*. Ele também cria um arquivo `manage.py`, responsável pelos comandos de gerenciamento do projeto daqui pra frente.
```sh
django-admin startproject config .
```

Inicie um aplicativo para seu projeto chamado `api`. Vai aparecer uma pasta chamada `api` com os arquivos básicos do aplicativo, como `models.py`, `views.py`, etc.
```sh
python manage.py startapp api
```

Já que iniciamos os arquivos básicos, podemos iniciar um projeto Git na pasta. Para que nenhum arquivo desnecessário vá para o repositório, crie um arquivo `.gitignore` com o conteúdo abaixo:
```
venv
__pycache__
*.sqlite3
media
```

Para iniciar o projeto Git e fazer o primeiro *commit*:
```sh
git init
git add .
git commit -m "Commit inicial"
```

## Configuração

Todas as configurações ficam em `config/settings.py`. Adicione os apps instalados ao `INSTALLED_APPS`:

```py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'django_filters',
    'corsheaders',
    'drf_spectacular',
    'api',
]
```

Adicione o *middleware* do CORS como o **primeiro** da lista `MIDDLEWARE`:

```py
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.security.SecurityMiddleware',
    ...
]
```

Ajuste o idioma e o fuso horário, para que as mensagens de erro saiam em português e as datas fiquem no horário local:

```py
LANGUAGE_CODE = 'pt-br'

TIME_ZONE = 'America/Fortaleza'
```

No topo do arquivo, importe o `timedelta`:

```py
from datetime import timedelta
from pathlib import Path
```

E, no final do arquivo, adicione:

```py
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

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

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=30),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=1),
}

SPECTACULAR_SETTINGS = {
    'TITLE': 'Spotifake API',
}

CORS_ALLOWED_ORIGINS = [
    'http://localhost:5173',
]
```

- `MEDIA_URL` e `MEDIA_ROOT`: onde ficam as imagens enviadas (pasta `media/`);
- `DEFAULT_AUTHENTICATION_CLASSES`: aceita o token JWT (`Authorization: Bearer <token>`) e também a sessão do admin, para usar a interface navegável do DRF;
- `DEFAULT_PERMISSION_CLASSES`: por padrão, tudo exige login. Liberamos o que for público em cada *view*;
- `DEFAULT_PAGINATION_CLASS` e `PAGE_SIZE`: listas paginadas de 10 em 10;
- `DEFAULT_FILTER_BACKENDS`: filtros, busca (`?search=`) e ordenação (`?ordering=`) em todas as listas;
- `SIMPLE_JWT`: o `access` vale 30 minutos e o `refresh`, 1 dia;
- `CORS_ALLOWED_ORIGINS`: o endereço do cliente React (Vite) que pode acessar a API.

## Models

Os *Models* definem a estrutura dos dados. O arquivo `api/models.py` terá o seguinte conteúdo:

```py
from django.contrib.auth.models import User
from django.core.validators import MaxValueValidator, MinValueValidator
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

    def __str__(self):
        return self.nome


class Musica(models.Model):
    album = models.ForeignKey(Album, on_delete=models.CASCADE,
                              related_name='musicas')
    nome = models.CharField(max_length=100)
    segundos = models.IntegerField()

    def __str__(self):
        return self.nome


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

    def __str__(self):
        return f'{self.album} ({self.artista})'
```

Alguns detalhes:

- `related_name` define o nome do caminho inverso: `artista.albuns.all()`, `album.musicas.all()`, `album.avaliacoes.all()`;
- `on_delete=models.PROTECT` impede excluir um artista que tem álbuns;
- `favoritos` é uma relação muitos-para-muitos com os usuários: `album.favoritos.add(usuario)`;
- `ImageField` guarda a imagem em `media/capas/`;
- `UniqueConstraint` garante, no banco, uma avaliação por usuário e álbum;
- `TextChoices` define os status possíveis da sugestão. No código usamos `Sugestao.Status.PENDENTE`; no JSON aparece `"pendente"`.

Com os Models definidos, crie e aplique as *migrations*:
```sh
python manage.py makemigrations
python manage.py migrate
```

Faremos isso sempre que os Models forem modificados, ou quando formos inicializar o projeto em outro computador.

## Admin

O admin do Django é útil para cadastrar dados de teste e conferir o que a API salvou. Configure o `api/admin.py`:

```py
from django.contrib import admin

from .models import Album, Artista, Avaliacao, Musica, Sugestao


class MusicaInline(admin.TabularInline):
    model = Musica
    extra = 1


@admin.register(Album)
class AlbumAdmin(admin.ModelAdmin):
    list_display = ['nome', 'artista', 'ano']
    list_filter = ['artista']
    search_fields = ['nome']
    inlines = [MusicaInline]


@admin.register(Sugestao)
class SugestaoAdmin(admin.ModelAdmin):
    list_display = ['album', 'artista', 'usuario', 'status', 'criada_em']
    list_filter = ['status']


admin.site.register(Artista)
admin.site.register(Avaliacao)
```

O `MusicaInline` permite cadastrar as músicas na mesma página do álbum.

Crie um *superuser*. Ele também será o **administrador** da API, porque tem `is_staff = True`:
```sh
python manage.py createsuperuser
```

Use um e-mail como *username* (ex.: `admin@spotifake.com`), já que os usuários da API fazem login com o e-mail.

## Serializers

Os *serializers* traduzem os objetos do sistema em JSON, que é enviado ao cliente, e validam o JSON que chega do cliente. Crie o arquivo `api/serializers.py`:

```py
from django.contrib.auth.models import User
from django.contrib.auth.password_validation import validate_password
from django.db import transaction
from rest_framework import serializers

from .models import Album, Artista, Avaliacao, Musica, Sugestao


class ArtistaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Artista
        fields = ['id', 'nome', 'local', 'ano_criacao', 'contato']

    def to_representation(self, obj):
        dados = super().to_representation(obj)
        request = self.context.get('request')
        if not (request and request.user.is_staff):
            dados['contato'] = None
        return dados


class MusicaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Musica
        fields = ['id', 'nome', 'segundos']


class AlbumSerializer(serializers.ModelSerializer):
    artista_nome = serializers.CharField(source='artista.nome',
                                         read_only=True)
    musicas = MusicaSerializer(many=True, read_only=True)
    nota_media = serializers.FloatField(read_only=True)
    total_avaliacoes = serializers.IntegerField(read_only=True)
    favoritado = serializers.SerializerMethodField()

    class Meta:
        model = Album
        fields = ['id', 'nome', 'ano', 'artista', 'artista_nome', 'capa',
                  'musicas', 'nota_media', 'total_avaliacoes', 'favoritado']

    def get_favoritado(self, obj) -> bool:
        request = self.context.get('request')
        if not (request and request.user.is_authenticated):
            return False
        return obj.favoritos.filter(pk=request.user.pk).exists()

    def validate_ano(self, valor):
        if valor < 1900:
            raise serializers.ValidationError('Ano inválido.')
        return valor

    def validate(self, dados):
        # no PATCH, o campo pode não vir: use o valor atual
        artista = dados.get('artista', getattr(self.instance, 'artista', None))
        ano = dados.get('ano', getattr(self.instance, 'ano', None))
        if artista and ano and ano < artista.ano_criacao:
            raise serializers.ValidationError(
                {'ano': 'Anterior à criação do artista.'})
        return dados


class AlbumComMusicasSerializer(AlbumSerializer):
    musicas = MusicaSerializer(many=True)

    def validate_musicas(self, valor):
        if not valor:
            raise serializers.ValidationError('Informe as músicas.')
        return valor

    @transaction.atomic
    def create(self, dados):
        musicas = dados.pop('musicas')
        album = Album.objects.create(**dados)
        for musica in musicas:
            Musica.objects.create(album=album, **musica)
        return album


class AvaliacaoSerializer(serializers.ModelSerializer):
    usuario_nome = serializers.CharField(source='usuario.first_name',
                                         read_only=True)

    class Meta:
        model = Avaliacao
        fields = ['id', 'usuario_nome', 'nota', 'comentario', 'criada_em']

    def validate(self, dados):
        usuario = self.context['request'].user
        album = self.context['album']
        if Avaliacao.objects.filter(album=album, usuario=usuario).exists():
            raise serializers.ValidationError('Você já avaliou este álbum.')
        return dados


class SugestaoSerializer(serializers.ModelSerializer):
    usuario_nome = serializers.CharField(source='usuario.first_name',
                                         read_only=True)

    class Meta:
        model = Sugestao
        fields = ['id', 'usuario', 'usuario_nome', 'artista', 'album',
                  'status', 'motivo', 'criada_em']
        read_only_fields = ['usuario', 'status', 'motivo', 'criada_em']

    def validate(self, dados):
        usuario = self.context['request'].user
        pendentes = Sugestao.objects.filter(
            usuario=usuario, status=Sugestao.Status.PENDENTE)
        if self.instance is None and pendentes.count() >= 3:
            raise serializers.ValidationError(
                'Você já tem 3 sugestões pendentes.')
        return dados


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


class EuSerializer(serializers.ModelSerializer):
    nome = serializers.CharField(source='first_name')

    class Meta:
        model = User
        fields = ['id', 'nome', 'email', 'is_staff']
        read_only_fields = ['id', 'email', 'is_staff']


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
```

O que cada parte faz:

- **`ArtistaSerializer`**: o `to_representation` esconde o `contato` de quem não é administrador. Usamos `self.context.get('request')` porque nem sempre há uma requisição (ex.: no `shell`);
- **`AlbumSerializer`**:
    - `artista_nome` busca o nome do artista pelo `source`, evitando outra requisição no cliente;
    - `musicas` mostra as músicas do álbum (somente leitura);
    - `nota_media` e `total_avaliacoes` são calculados pelo banco na *view* (com `annotate`); aqui só declaramos que existem;
    - `favoritado` é calculado em Python para cada álbum, porque depende do usuário logado;
    - `validate_ano` valida um campo; `validate` valida campos juntos. No `PATCH`, um campo pode não vir na requisição, então usamos o valor atual (`self.instance`);
- **`AlbumComMusicasSerializer`**: herda do anterior, mas aceita a lista de músicas na criação. O `create` padrão não sabe salvar listas aninhadas, então o sobrescrevemos. O `transaction.atomic` garante que, se uma música falhar, nada é salvo;
- **`AvaliacaoSerializer`**: o usuário vem do token, então o DRF não consegue validar a `UniqueConstraint` sozinho. Sem a verificação do `validate`, a avaliação repetida daria erro **500**;
- **`SugestaoSerializer`**: `read_only_fields` impede que o cliente envie `usuario`, `status` e `motivo`. O `validate` limita a 3 sugestões pendentes por usuário;
- **`CadastroSerializer`**: um `Serializer` comum (não ligado a um Model). Valida o e-mail repetido e a força da senha com os validadores do Django, e cria o usuário com `create_user`, que guarda o *hash* da senha;
- **`EuSerializer`** e **`AlterarSenhaSerializer`**: dados e troca de senha do usuário logado.

Os erros de validação viram respostas **400** automaticamente:

```json
{ "ano": ["Anterior à criação do artista."] }
{ "non_field_errors": ["Você já tem 3 sugestões pendentes."] }
```

## Permissões

As permissões decidem quem pode fazer o quê. Crie o arquivo `api/permissions.py`:

```py
from rest_framework.permissions import SAFE_METHODS, BasePermission


class SomenteAdminEscreve(BasePermission):
    """Leitura para todos, escrita só para o administrador."""

    def has_permission(self, request, view):
        if request.method in SAFE_METHODS:
            return True
        return request.user.is_staff


class SomenteAutorEdita(BasePermission):
    """Só o autor do objeto pode alterá-lo."""

    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        return obj.usuario == request.user
```

- `has_permission` vale para a requisição inteira. `SAFE_METHODS` são os métodos de leitura (`GET`, `HEAD` e `OPTIONS`);
- `has_object_permission` vale para um objeto específico, e só é verificada nas rotas com id (dentro do `get_object()`).

## Filtros

Os filtros simples (`?artista=1`) poderiam ser declarados direto na *view*, mas faixas de valores, listas e filtros por método precisam de um `FilterSet`. Crie o arquivo `api/filters.py`:

```py
import django_filters

from .models import Album, Sugestao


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


class SugestaoFilter(django_filters.FilterSet):
    status = django_filters.MultipleChoiceFilter(
        choices=Sugestao.Status.choices)
    data = django_filters.DateFilter(field_name='criada_em',
                                     lookup_expr='date')
    com_motivo = django_filters.BooleanFilter(method='filtrar_motivo')

    class Meta:
        model = Sugestao
        fields = []

    def filtrar_motivo(self, queryset, name, value):
        if value:
            return queryset.exclude(motivo='')
        return queryset.filter(motivo='')
```

Exemplos de uso:

```
/api/albuns/?artista=1
/api/albuns/?ano_min=1990&ano_max=1999
/api/albuns/?nota_min=4
/api/sugestoes/?status=pendente&status=aprovada
/api/sugestoes/?data=2026-12-04
/api/sugestoes/?com_motivo=true
```

O `nota_min` filtra pelo campo `nota_media`, que não existe no Model: ele é criado pelo `annotate` na *view*.

## Views

As *views* recebem as requisições e montam as respostas. O arquivo `api/views.py` é o maior do projeto, então vamos por partes. Comece pelos *imports*:

```py
from django.db import transaction
from django.db.models import Avg, Count, ProtectedError
from django.db.models.functions import TruncMonth
from rest_framework import generics, status, viewsets
from rest_framework.decorators import action
from rest_framework.exceptions import ValidationError
from rest_framework.permissions import (AllowAny, IsAdminUser,
                                        IsAuthenticated,
                                        IsAuthenticatedOrReadOnly)
from rest_framework.response import Response

from .filters import AlbumFilter, SugestaoFilter
from .models import Album, Artista, Avaliacao, Sugestao
from .permissions import SomenteAdminEscreve, SomenteAutorEdita
from .serializers import (AlbumComMusicasSerializer, AlbumSerializer,
                          AlterarSenhaSerializer, ArtistaSerializer,
                          AvaliacaoSerializer, CadastroSerializer,
                          EuSerializer, SugestaoSerializer)
```

### Autenticação

O login e a renovação do token já vêm prontos no `simplejwt`. As outras três *views* de autenticação são *views* genéricas, que fazem só o necessário para um endpoint:

```py
class CadastroView(generics.CreateAPIView):
    """Cria um usuário comum."""
    serializer_class = CadastroSerializer
    permission_classes = [AllowAny]


class EuView(generics.RetrieveUpdateAPIView):
    """Dados do usuário logado."""
    serializer_class = EuSerializer

    def get_object(self):
        return self.request.user


class AlterarSenhaView(generics.GenericAPIView):
    """Troca a senha do usuário logado."""
    serializer_class = AlterarSenhaSerializer

    def post(self, request):
        s = self.get_serializer(data=request.data)
        s.is_valid(raise_exception=True)
        request.user.set_password(s.validated_data['nova_senha'])
        request.user.save()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

- `CadastroView` usa `AllowAny` para liberar o endpoint do `IsAuthenticated` global;
- `EuView` sobrescreve o `get_object` para retornar o próprio usuário logado;
- `AlterarSenhaView` responde **204** (sem conteúdo) quando dá certo.

### Artistas

```py
class ArtistaViewSet(viewsets.ModelViewSet):
    """Artistas. Leitura pública, escrita só do administrador."""
    queryset = Artista.objects.all()
    serializer_class = ArtistaSerializer
    permission_classes = [SomenteAdminEscreve]
    search_fields = ['nome', 'local']
    ordering_fields = ['nome', 'ano_criacao']
    ordering = ['nome']

    def perform_destroy(self, instance):
        try:
            instance.delete()
        except ProtectedError:
            raise ValidationError({'detail': 'Este artista possui álbuns.'})
```

- `SomenteAdminEscreve`: leitura pública, escrita só do administrador;
- `search_fields`, `ordering_fields` e `ordering`: busca, campos ordenáveis e ordem padrão;
- `perform_destroy`: o `PROTECT` geraria um `ProtectedError` (erro **500**). Transformamos em **400** com uma mensagem clara.

### Álbuns

```py
class AlbumViewSet(viewsets.ModelViewSet):
    """Álbuns. Leitura pública, escrita só do administrador."""
    permission_classes = [SomenteAdminEscreve]
    filterset_class = AlbumFilter
    search_fields = ['nome', 'artista__nome']
    ordering_fields = ['nome', 'ano', 'nota_media']
    ordering = ['nome']

    def get_queryset(self):
        return (Album.objects
                .select_related('artista')
                .prefetch_related('musicas')
                .annotate(nota_media=Avg('avaliacoes__nota'),
                          total_avaliacoes=Count('avaliacoes',
                                                 distinct=True)))

    def get_serializer_class(self):
        if self.action == 'create':
            return AlbumComMusicasSerializer
        return AlbumSerializer

    @action(detail=True, methods=['post', 'delete'],
            permission_classes=[IsAuthenticated])
    def favoritar(self, request, pk=None):
        album = self.get_object()
        if request.method == 'POST':
            album.favoritos.add(request.user)
        else:
            album.favoritos.remove(request.user)
        return Response(status=status.HTTP_204_NO_CONTENT)

    @action(detail=False, permission_classes=[IsAuthenticated])
    def favoritos(self, request):
        qs = self.filter_queryset(self.get_queryset())
        qs = qs.filter(favoritos=request.user)
        page = self.paginate_queryset(qs)
        serializer = self.get_serializer(page, many=True)
        return self.get_paginated_response(serializer.data)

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

        qs = album.avaliacoes.select_related('usuario').order_by('-criada_em')
        page = self.paginate_queryset(qs)
        serializer = AvaliacaoSerializer(page, many=True,
                                         context={'request': request})
        return self.get_paginated_response(serializer.data)

    @action(detail=False, permission_classes=[IsAdminUser])
    def estatisticas(self, request):
        por_mes = (Avaliacao.objects
                   .annotate(mes=TruncMonth('criada_em'))
                   .values('mes')
                   .annotate(total=Count('id'))
                   .order_by('mes'))
        artistas = (Artista.objects
                    .annotate(total=Count('albuns'))
                    .order_by('-total')
                    .values('nome', 'total')[:5])
        return Response({
            'albuns': Album.objects.count(),
            'nota_media': Avaliacao.objects.aggregate(m=Avg('nota'))['m'],
            'avaliacoes_por_mes': list(por_mes),
            'artistas_com_mais_albuns': list(artistas),
        })
```

- `get_queryset`: o `annotate` faz o banco calcular `nota_media` e `total_avaliacoes`, que assim podem ser filtrados e ordenados. `select_related` e `prefetch_related` evitam uma consulta extra por álbum;
- `get_serializer_class`: a criação usa o *serializer* com músicas; o resto usa o normal;
- `@action` cria endpoints além do CRUD:
    - `detail=True` age sobre um álbum (`/albuns/{id}/favoritar/`); `detail=False` age sobre a coleção (`/albuns/favoritos/`);
    - `methods` diz quais métodos HTTP a ação aceita (o padrão é só `GET`);
    - `permission_classes` substitui as permissões do *ViewSet* naquela ação;
- `favoritar` aceita `POST` (favorita) e `DELETE` (desfavorita) na mesma URL;
- `favoritos` e `avaliacoes` usam `paginate_queryset` e `get_paginated_response` para manter a paginação;
- `avaliacoes` é um sub-recurso: `GET` lista e `POST` cria. O álbum vai no `context` para o *serializer* validar a repetição;
- `estatisticas` usa agregações (`aggregate`, `annotate`, `TruncMonth`) e retorna um dicionário direto no `Response`, sem *serializer*.

### Sugestões

```py
class SugestaoViewSet(viewsets.ModelViewSet):
    """Sugestões de álbuns. Cada usuário vê as suas; o admin vê todas."""
    serializer_class = SugestaoSerializer
    filterset_class = SugestaoFilter
    ordering_fields = ['criada_em']
    ordering = ['-criada_em']

    def get_queryset(self):
        if getattr(self, 'swagger_fake_view', False):
            return Sugestao.objects.none()  # geração da documentação
        qs = Sugestao.objects.select_related('usuario')
        if not self.request.user.is_staff:
            qs = qs.filter(usuario=self.request.user)
        return qs

    def get_permissions(self):
        if self.action in ['update', 'partial_update', 'destroy']:
            return [IsAuthenticated(), SomenteAutorEdita()]
        return super().get_permissions()

    def perform_create(self, serializer):
        serializer.save(usuario=self.request.user)

    def perform_update(self, serializer):
        if serializer.instance.status != Sugestao.Status.PENDENTE:
            raise ValidationError(
                {'detail': 'Só sugestões pendentes podem ser alteradas.'})
        serializer.save()

    @action(detail=True, methods=['post'], permission_classes=[IsAdminUser])
    def aprovar(self, request, pk=None):
        sugestao = self.get_object()
        if sugestao.status != Sugestao.Status.PENDENTE:
            raise ValidationError(
                {'detail': 'Só sugestões pendentes podem ser aprovadas.'})
        with transaction.atomic():
            sugestao.status = Sugestao.Status.APROVADA
            sugestao.save()
            # sugestões pendentes do mesmo álbum são recusadas
            (Sugestao.objects
                .filter(album__iexact=sugestao.album,
                        status=Sugestao.Status.PENDENTE)
                .update(status=Sugestao.Status.RECUSADA,
                        motivo='Álbum já sugerido.'))
        return Response(self.get_serializer(sugestao).data)

    @action(detail=True, methods=['post'], permission_classes=[IsAdminUser])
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

- `get_queryset`: o usuário comum só vê as próprias sugestões; as de outros usuários dão **404**. O primeiro `if` só serve para a geração da documentação, que roda sem usuário logado;
- `get_permissions`: só o autor altera ou exclui (`SomenteAutorEdita`). As outras ações usam as permissões padrão (ou as do `@action`);
- `perform_create`: o dono é sempre o usuário do token, nunca um campo enviado pelo cliente;
- `perform_update`: só sugestões pendentes podem ser alteradas;
- `aprovar` e `recusar` são as transições de status. O `status` não muda por `PATCH` (é somente leitura no *serializer*), só por essas ações. Uma transição inválida responde **400** com `detail`;
- Em `aprovar`, o `transaction.atomic` garante que a aprovação e a recusa das sugestões repetidas aconteçam juntas.

## URLs

Por último, configure as rotas no arquivo `config/urls.py`:

```py
from django.conf import settings
from django.conf.urls.static import static
from django.contrib import admin
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from rest_framework import routers
from rest_framework_simplejwt.views import (TokenObtainPairView,
                                            TokenRefreshView)

from api import views

router = routers.DefaultRouter()
router.register(r'artistas', views.ArtistaViewSet)
router.register(r'albuns', views.AlbumViewSet, basename='album')
router.register(r'sugestoes', views.SugestaoViewSet, basename='sugestao')

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/auth/login/', TokenObtainPairView.as_view()),
    path('api/auth/renovar/', TokenRefreshView.as_view()),
    path('api/auth/cadastro/', views.CadastroView.as_view()),
    path('api/auth/eu/', views.EuView.as_view()),
    path('api/auth/alterar-senha/', views.AlterarSenhaView.as_view()),
    path('api/schema/', SpectacularAPIView.as_view(), name='schema'),
    path('api/docs/', SpectacularSwaggerView.as_view(url_name='schema')),
    path('api/', include(router.urls)),
]

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

- O `DefaultRouter` gera as rotas do CRUD e das ações de cada *ViewSet*;
- O `basename` é obrigatório quando o *ViewSet* não tem o atributo `queryset` (usa `get_queryset`);
- `static(...)` serve as imagens enviadas durante o desenvolvimento.

Nossa API está pronta. Rode o servidor:
```sh
python manage.py runserver
```

Não esqueça de adicionar e fazer o *commit* dos arquivos criados.

## Testando a API

### Interface navegável e Swagger

- http://127.0.0.1:8000/api/: interface navegável do DRF. Para testar os endpoints que exigem login, entre antes pelo http://127.0.0.1:8000/admin/;
- http://127.0.0.1:8000/api/docs/: documentação Swagger, com todos os endpoints, campos e filtros. Faça login em `/api/auth/login/`, copie o `access`, clique em **Authorize** e cole o token.

### Pelo terminal

Cadastre um usuário e faça login:
```sh
curl -X POST http://127.0.0.1:8000/api/auth/cadastro/ \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "umaSenhaForte123"}'

curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "ana@email.com", "password": "umaSenhaForte123"}'
```

Copie o `access` da resposta e use nas próximas requisições:
```sh
curl -X POST http://127.0.0.1:8000/api/sugestoes/ \
  -H "Authorization: Bearer <access>" \
  -H "Content-Type: application/json" \
  -d '{"artista": "Mundo Livre S/A", "album": "Samba Esquema Noise"}'
```

Com o token do administrador, crie um álbum com músicas:
```sh
curl -X POST http://127.0.0.1:8000/api/albuns/ \
  -H "Authorization: Bearer <access do admin>" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Afrociberdelia", "ano": 1996, "artista": 1,
       "musicas": [{"nome": "Mateus Enter", "segundos": 74}]}'
```

E aprove a sugestão:
```sh
curl -X POST http://127.0.0.1:8000/api/sugestoes/1/aprovar/ \
  -H "Authorization: Bearer <access do admin>"
```

Clientes HTTP como o [Bruno](https://www.usebruno.com/), o Postman e o Insomnia facilitam esses testes.

Teste também o que **não** deve funcionar:

- Criar um álbum com o token de um usuário comum (**403**);
- Ver a sugestão de outro usuário (**404**);
- Aprovar uma sugestão já aprovada (**400**);
- Avaliar o mesmo álbum duas vezes (**400**);
- Excluir um artista que tem álbuns (**400**);
- Qualquer endpoint logado sem o token (**401**).

## Dados de exemplo

Depois de cadastrar alguns dados (pelo admin ou pela API), exporte-os para uma *fixture*:
```sh
mkdir api/fixtures
python manage.py dumpdata auth.user api --indent 2 -o api/fixtures/dados.json
```

Em outro computador, ou depois de apagar o banco, recrie tudo com:
```sh
python manage.py migrate
python manage.py loaddata dados
```

As senhas são exportadas com *hash*, então anote os logins e senhas de teste no `README.md`. As imagens não vão na *fixture*: elas ficam na pasta `media/`.

## Consumindo pelo React

O cliente React usa a API como qualquer outra (aulas 14 e 15). Guarde o endereço em uma variável de ambiente no arquivo `.env` do projeto React:

```
VITE_API_URL=http://127.0.0.1:8000/api
```

```js
const API = import.meta.env.VITE_API_URL

const resp = await fetch(`${API}/sugestoes/`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${access}`,
  },
  body: JSON.stringify({ artista: 'Mundo Livre S/A', album: 'Samba Esquema Noise' }),
})
```

Para enviar a capa de um álbum, use `FormData` e **não** defina o `Content-Type`:

```js
const form = new FormData()
form.append('capa', evento.target.files[0])  // de um <input type="file">

await fetch(`${API}/albuns/${id}/`, {
  method: 'PATCH',
  headers: { Authorization: `Bearer ${access}` },
  body: form,
})
```

Se o cliente rodar em outra porta, adicione o endereço ao `CORS_ALLOWED_ORIGINS`.

## Desafios

Para praticar, implemente no Spotifake:

- Um campo `ativo` no álbum: álbuns inativos não aparecem para quem não é administrador;
- Uma ação `GET /api/artistas/{id}/albuns/` com os álbuns do artista;
- Um limite de 10 favoritos por usuário;
- Um filtro `com_capa=true` nos álbuns;
- Um endpoint `GET /api/albuns/ranking/` com os 5 álbuns de maior nota média (com pelo menos 2 avaliações).
