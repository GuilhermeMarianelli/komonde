**Briefing para desenvolvimento da plataforma Komonde**

Exemplo de posicionamento: “Descubra o que fazer hoje em Foz do Iguaçu.”

**Objetivo do produto**

Criar uma plataforma web responsiva que centralize a agenda de estabelecimentos, eventos, atrações e experiências de uma cidade.

A plataforma deve permitir que usuários encontrem rapidamente opções do que fazer no dia, à noite, no fim de semana ou em uma data específica, sem precisar pesquisar individualmente os perfis de Instagram de bares, restaurantes, casas de show, produtores e espaços culturais.

O sistema deve permitir que estabelecimentos e organizadores criem e gerenciem suas próprias agendas, enquanto o público consulta os eventos de forma simples, organizada e atualizada.

**Problema que a plataforma resolve**

Atualmente, informações sobre shows, festas, música ao vivo, eventos gastronômicos, atrações culturais e programações de estabelecimentos estão espalhadas em redes sociais, stories, grupos de WhatsApp e perfis individuais.

Isso gera dificuldade para o usuário descobrir:

o que está acontecendo hoje;
quais locais estão abertos;
quais atrações estão em andamento;
quais eventos começam nas próximas horas;
quanto custa;
onde fica;
como reservar ou comprar ingresso.

A plataforma deve organizar essas informações em um único ambiente confiável e fácil de pesquisar.

**Público-alvo**
**Usuário final**

Pessoas que procuram opções de lazer, entretenimento, gastronomia, cultura, música, eventos e experiências na cidade.

Também deve atender turistas, visitantes, moradores recém-chegados e pessoas que desejam descobrir programações locais.

**Estabelecimentos e organizadores**

Bares, restaurantes, pubs, casas de show, clubes, hotéis, produtores de eventos, espaços culturais, feiras, atrações turísticas, organizadores de festas e eventos esportivos.

**Administradores da plataforma**

Equipe responsável por aprovar estabelecimentos, revisar eventos, gerenciar destaques, controlar categorias e acompanhar métricas.

**Estrutura principal da plataforma**

**Página inicial**

A página inicial deve destacar a descoberta rápida de eventos.

Seções principais:

campo de busca;
seleção de data: hoje, amanhã, fim de semana e calendário;
seção “Acontecendo agora”;
seção “Começa em breve”;
seção “Eventos de hoje”;
eventos em destaque;
categorias de interesse;
locais e estabelecimentos em destaque;
chamada para estabelecimentos cadastrarem sua agenda;
mapa ou acesso rápido ao mapa.

A primeira pergunta que o usuário deve conseguir responder é:

“O que tem para fazer hoje na cidade?”

**Página de eventos**

Lista de eventos com filtros avançados.

Cada card de evento deve mostrar:

imagem;
nome do evento;
data;
horário de início e término;
estabelecimento;
categoria;
valor ou indicação de gratuito;
endereço ou bairro;
botão para ver detalhes.

Filtros desejados:

hoje;
amanhã;
fim de semana;
data personalizada;
acontecendo agora;
gratuito;
pago;
faixa de preço;
música ao vivo;
festa;
gastronomia;
cultura;
família;
infantil;
esportes;
eventos turísticos;
localização ou bairro;
horário;
tipo musical.

**Página de detalhes do evento**

Cada evento deve possuir uma página própria com:

imagem de capa;
nome;
descrição;
data;
horário de início;
horário de término;
atrações;
valor de entrada;
informações como couvert, lista, consumo mínimo ou entrada gratuita;
classificação indicativa;
endereço completo;
mapa;
nome do estabelecimento;
botão de WhatsApp;
botão de Instagram;
botão de reserva;
botão de compra de ingresso, quando houver;
eventos relacionados;
botão para favoritar ou compartilhar.

**Página do estabelecimento**

Cada estabelecimento deve possuir um perfil público.

Informações esperadas:

logo e imagem de capa;
nome;
categoria;
descrição;
endereço;
localização no mapa;
horário de funcionamento;
telefone;
WhatsApp;
Instagram;
site;
comodidades;
agenda futura;
eventos em andamento;
histórico ou eventos recentes;
botão para seguir ou favoritar.

Comodidades que podem ser marcadas:

estacionamento;
acessibilidade;
espaço infantil;
pet friendly;
área externa;
wi-fi;
reserva disponível;
venda de ingressos;
pagamento por cartão;
ambiente climatizado.
Áreas logadas
Cadastro e login de usuário

Permitir cadastro por:

e-mail e senha;
Google;
futuramente, Apple ou redes sociais.

Funções do usuário:

favoritar eventos;
seguir estabelecimentos;
salvar categorias de interesse;
receber notificações;
consultar eventos salvos;
editar perfil.

**Painel do estabelecimento**

O estabelecimento deve ter uma área administrativa simples e intuitiva.

Funcionalidades:

criar e editar perfil;
cadastrar eventos;
editar eventos;
duplicar eventos recorrentes;
cancelar eventos;
informar alteração de horário;
adicionar atrações;
adicionar imagens;
inserir valor, link de ingresso, reserva ou WhatsApp;
acompanhar visualizações;
gerenciar plano contratado;
solicitar destaque de evento.

O cadastro de um evento deve ser rápido e levar poucos minutos.

Campos mínimos:

título;
categoria;
data;
horário de início;
horário de término;
descrição;
atração ou artistas;
valor;
imagem;
endereço;
link de ingresso, reserva ou WhatsApp;
observações adicionais.

**Painel administrativo**

A área administrativa deve permitir:

aprovar ou rejeitar estabelecimentos;
aprovar, editar ou remover eventos;
controlar categorias;
destacar eventos;
destacar estabelecimentos;
bloquear contas;
editar conteúdos institucionais;
acompanhar quantidade de eventos publicados;
acompanhar usuários cadastrados;
acompanhar estabelecimentos ativos;
visualizar eventos mais acessados;
gerenciar planos e pagamentos.
Regras importantes do sistema
Um evento só deve aparecer como “Acontecendo agora” entre o horário de início e término cadastrado.
Eventos encerrados não devem aparecer em destaque na agenda do dia.
Eventos cancelados devem permanecer com aviso de cancelamento ou ser ocultados, conforme decisão administrativa.
Estabelecimentos só podem publicar após aprovação, pelo menos na primeira versão.
Eventos podem ser classificados como gratuitos, pagos ou com valor a consultar.
O sistema deve aceitar eventos recorrentes, como música ao vivo toda sexta-feira.
Horários devem seguir o fuso horário de Brasília.
A plataforma deve ser mobile-first, pois a maior parte do acesso será por celular.
O sistema deve ter boa performance e carregamento rápido.
Links externos de ingresso, reserva, Instagram e WhatsApp devem ser facilmente acessíveis.
Monetização prevista

A primeira versão deve estar preparada para planos de assinatura para estabelecimentos.

Sugestão de estrutura:

Plano gratuito
perfil básico;
número limitado de eventos;
presença na busca comum;
sem destaque.
Plano profissional
mais eventos;
destaque na busca;
acesso a métricas;
fotos adicionais;
prioridade em categorias;
botão de reserva ou promoção em evidência.

**Eventos patrocinados**

Possibilidade de pagar para aparecer em posições de destaque:

página inicial;
seção “Hoje”;
topo de categoria;
mapa;
campanhas especiais de fim de semana.
Pagamentos

Preparar integração com:

Pix;
cartão de crédito;
assinatura recorrente;
boleto, se necessário.

Para o mercado brasileiro, uma integração com Asaas, Mercado Pago, Pagar.me ou Stripe com Pix pode ser considerada. A decisão final depende de taxas, recorrência, emissão fiscal e facilidade de integração.

**Tecnologias e arquitetura desejadas**

A plataforma deve ser desenvolvida como aplicação web moderna, responsiva e escalável.

Sugestão inicial:

Front-end: React ou Next.js;
banco de dados e autenticação: Supabase;
hospedagem: Vercel, Cloudflare ou infraestrutura equivalente;
mapas: Google Maps ou Mapbox;
pagamentos: Asaas, Mercado Pago, Pagar.me ou Stripe;
notificações: e-mail e WhatsApp em etapa posterior;
painel administrativo com controle de permissões.

Utilizar perfis de acesso separados:

visitante;
usuário;
estabelecimento;
administrador.

**Direção visual e experiência**

A experiência deve ser simples, moderna e muito visual.

Referências de comportamento:

descoberta rápida como um guia de lazer;
navegação intuitiva;
cards visualmente atraentes;
informações objetivas;
poucos cliques até encontrar uma opção;
destaque para data, horário, localização e preço;
filtros fáceis de usar no celular.

Evitar uma interface carregada, com excesso de banners ou elementos que dificultem a decisão do usuário.

A sensação deve ser:

“Abri a plataforma, vi o que tem hoje e escolhi para onde ir.”

**Escopo do MVP**

A primeira versão deve incluir apenas:

página inicial;
listagem de eventos;
filtros;
busca;
página de detalhes do evento;
página de estabelecimento;
mapa;
cadastro e login;
painel do estabelecimento;
criação e edição de eventos;
painel administrativo;
aprovação de cadastros;
destaque manual de eventos;
links de WhatsApp, Instagram, reserva e ingressos;
planos de assinatura básicos.

Não incluir inicialmente:

venda própria de ingressos;
avaliações públicas;
comentários;
rede social interna;
chat;
sistema complexo de reservas;
gamificação;
aplicativo nativo para Android e iPhone.

##
