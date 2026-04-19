# NaayMedals

Sistema de medalhas para servidores Minecraft da rede Naay.

## Características

- Medalhas desbloqueáveis por achievements
- Sistema de XP por medalhas
- Interface de visualização
- Persistência em banco de dados
- Medalhas exclusivas

## Medalhas Disponíveis

| Medalha | Ícone | Descrição | XP |
|--------|------|----------|-----|
| Ouro | ★ | Vencer 1 partida | 100 |
| Prata | ★★ | Morrer 10 vezes | 50 |
| Bronze | ★★ | Morrer 1 vez | 25 |
| Assassino | † | Matar 100 jogadores | 200 |
| Sobrevivente | ✚ | Sobreviver 50 jogos | 150 |

## Como Desbloquear

### Ouro
- Vencer 1 partida em qualquer minigame

### Prata
- Morrer 10 vezes no servidor

### Bronze
- Morrer 1 vez no servidor

### Assassino
- Matar 100 jogadores

### Sobrevivente
- Completar 50 jogos

## Instalação

1. Instale o NaayCore primeiro
2. Baixe o NaayMedals
3. Coloque no diretório `plugins/` do seu servidor
4. Configure o `config.yml` se necessário
5. Reinicie o servidor

## Comandos

| Comando | Descrição |
|--------|-----------|
| `/medal` | Ver suas medalhas |
| `/medal list` | Ver todas as medalhas disponíveis |

## API

```java
// Obter medalhas do jogador
List<MedalManager.Medal> medals = MedalManager.getPlayerMedals(player);

// Adicionar medalhas
MedalManager.addMedal(player, "gold");
```

## Configuração

```yaml
medals:
  gold:
    name: "Ouro"
    icon: "§e★"
    description: "Medalha de Ouro"
    xp: 100
  silver:
    name: "Prata"
    icon: "§7★★"
    description: "Medalha de Prata"
    xp: 50
```

## Tabela MySQL

O sistema cria automaticamente a tabela `player_medals` no banco de dados.

```sql
CREATE TABLE IF NOT EXISTS player_medals (
  id INT AUTO_INCREMENT PRIMARY KEY,
  player VARCHAR(16) UNIQUE,
  medals TEXT
);
```

## Interface

As medalhas aparecem no chat quando você as obtém:
```
§aVocê ganhou a medalha §cBronze§a!
```

## Placesholders

| Placeholder | Descrição |
|------------|-----------|
| `%naay_medals_count%` | Número de medalhas |

## Permissões

Não há permissões específicas para medalhas - elas são desbloqueadas automaticamente ao atingir os objetivos.

## Autores

- **NaayDev** - Criador original

## Suporte

Para suporte, entre em contato no Discord da comunidade.