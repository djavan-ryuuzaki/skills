# Exemplos de padrões em PHP

Os exemplos usam PHP 8.1 ou superior. Salve cada bloco em um arquivo separado e execute com `php nome-do-arquivo.php`. Cada bloco verifica os resultados esperados e lança uma exceção se o comportamento mudar.

## Strategy para cotação de frete

Quando os dois algoritmos são conhecidos e cada um tem uma operação, uma closure basta. O seletor conhece as modalidades e entrega uma política a quem faz o cálculo. A entrada externa deve ser convertida para `Modalidade` na fronteira da aplicação.

```php
<?php

declare(strict_types=1);

enum Modalidade: string
{
    case Economico = 'economico';
    case Expresso = 'expresso';
}

function politicaDeFrete(Modalidade $modalidade): Closure
{
    return match ($modalidade) {
        Modalidade::Economico => static fn (int $subtotal): int => $subtotal >= 15_000 ? 0 : 1_490,
        Modalidade::Expresso => static fn (int $subtotal): int => 2_990,
    };
}

$economico = politicaDeFrete(Modalidade::Economico);
$expresso = politicaDeFrete(Modalidade::Expresso);

if ($economico(14_999) !== 1_490 || $economico(15_000) !== 0 || $expresso(15_000) !== 2_990) {
    throw new RuntimeException('Resultado de frete inesperado.');
}
```

Se uma política passar a usar um SDK ou carregar configuração própria, avalie uma classe invocável ou uma implementação de uma interface tipada. Se as modalidades forem adicionadas por extensões, avalie um registro explícito com tratamento para chaves ausentes ou duplicadas.

## Transição de estado de um pedido

Os valores das variantes podem compor o formato persistido. A regra de transição fica em um ponto único e cobre todos os estados conhecidos.

```php
<?php

declare(strict_types=1);

enum EstadoPedido: string
{
    case Pendente = 'pendente';
    case Confirmado = 'confirmado';
    case Cancelado = 'cancelado';

    public function confirmar(): self
    {
        return match ($this) {
            self::Pendente => self::Confirmado,
            self::Confirmado, self::Cancelado => throw new DomainException('Pedido fora do estado pendente.'),
        };
    }
}

if (EstadoPedido::Pendente->confirmar() !== EstadoPedido::Confirmado) {
    throw new RuntimeException('O pedido pendente deveria ser confirmado.');
}

foreach ([EstadoPedido::Confirmado, EstadoPedido::Cancelado] as $estado) {
    try {
        $estado->confirmar();
    } catch (DomainException) {
        continue;
    }

    throw new RuntimeException('A transição deveria ter sido rejeitada.');
}
```

Ao ler um valor externo, `EstadoPedido::tryFrom($valor)` devolve `null` para uma string desconhecida. Trate esse caso antes de invocar uma transição. Se a aplicação persistir a mudança, verifique se atualizações concorrentes podem invalidar a decisão tomada sobre o estado lido.
