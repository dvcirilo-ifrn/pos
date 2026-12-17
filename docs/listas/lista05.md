# Unidade 04 - Lista 01

1. Quais boas práticas devem ser seguidas no projeto dos *endpoints* de uma API REST? Por que usar substantivos em vez de verbos nas URLs? Dê exemplos.
1. Quais códigos de status HTTP um serviço REST deve retornar quando um recurso é criado, removido, recebe dados inválidos, a requisição não tem autenticação, o usuário não tem permissão e o recurso não existe?
1. O que é versionamento de uma API? Que tipo de mudança exige uma nova versão e qual não exige?
1. O que é o Django REST Framework (DRF)? Qual o papel dos arquivos `serializers.py`, `views.py`, `permissions.py`, `filters.py` e `urls.py` em um projeto DRF?
1. O que é um *serializer*? Como funciona o `ModelSerializer` e para que serve o atributo `read_only_fields`?
1. Como validar dados em um *serializer*? Qual a diferença entre os métodos `validate_<campo>` e `validate`?
1. Como exibir dados de um objeto relacionado na resposta de um *serializer*? Explique o uso de `source` e de *serializers* aninhados.
1. Por que é necessário sobrescrever o método `create` para salvar um *serializer* aninhado (ex. álbum com músicas)? Para que serve o `@transaction.atomic`?
1. Qual a diferença entre calcular um campo com `SerializerMethodField` e com `annotate` no `get_queryset`?
1. O que são *ViewSets* e *Routers* no DRF? Quais rotas e ações são geradas a partir de um `ModelViewSet`?
1. Como funciona a autenticação JWT com o `djangorestframework-simplejwt`? Qual o papel dos tokens `access` e `refresh`?
1. Qual a diferença entre os métodos `has_permission` e `has_object_permission` de uma permissão personalizada? Dê um exemplo de uso de cada.
1. Como garantir que um usuário comum só liste e crie os próprios registros em um *ViewSet*? Explique o uso de `get_queryset` e `perform_create`.
1. O que são ações customizadas (`@action`) em um *ViewSet*? Qual a diferença entre `detail=True` e `detail=False`?
1. Como configurar paginação, filtragem, busca e ordenação no DRF? O que é CORS e por que ele precisa ser configurado no serviço consumido por um cliente React?
