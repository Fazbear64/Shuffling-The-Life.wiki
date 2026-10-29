```mermaid
classDiagram
    class Partida {
        +int ronda_actual
        +int tiradas_tragaperras
        +string estado
        +avanzar_oleada()
    }

    class Jugador {
        +string nombre
        +int vida
        +int daño
        +float velocidad
        +atacar()
        +recibir_daño()
    }

    class PersonajeMenu {
        +string id_personaje
        +string nombre
        +int bonificacion_vida
        +float bonificacion_daño
        +float bonificacion_velocidad
        +string arma_preferida
        +bool desbloqueado
    }

    class Arma {
        +string nombre
        +string tipo
        +int daño_base
        +float cadencia
        +disparar()
    }

    class Tragaperras {
        +list armas_disponibles
        +girar() Arma
    }

    class Tienda {
        +list cartas_mejora
        +list cartas_tarot
        +mostrar_cartas_mejora()
        +seleccionar_tarot() CartaTarot
    }

    class CartaMejora {
        +string titulo
        +string descripcion
        +string tipo_mejora
        +float valor
    }

    class CartaTarot {
        +string nombre
        +string efecto
        +string tipo_efecto
        +float probabilidad
    }

    class Enemigo {
        +string tipo
        +int vida
        +int daño
        +bool es_jefe
        +atacar()
    }

    Partida "1" --> "1" Jugador : gestiona
    Jugador "1" --> "0..1" Arma : equipa
    Jugador "0..*" --> "0..*" CartaTarot : aplica efectos de
    Tragaperras "1" --> "1..*" Arma : otorga aleatoriamente
    Tienda "1" --> "0..*" CartaMejora : ofrece (Balatro)
    Tienda "1" --> "0..*" CartaTarot : ofrece consumibles
    Partida "1" --> "1" Tragaperras : activa cada 3 rondas
    Partida "1" --> "1" Tienda : abre tras 3 tragaperras
    Partida "1" --> "1" Enemigo : genera oleadas y jefes
    PersonajeMenu "1" --> "1" Jugador : configura atributos