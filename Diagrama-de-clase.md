```python
class Partida:
    def __init__(self, jugador: "Jugador"):
        self.jugador = jugador
        self.ronda_actual = 1
        self.tiradas_tragaperras = 0
        self.estado = "EN_JUEGO" # EN_JUEGO, TIENDA, JEFE

    def avanzar_oleada(self):
        pass

class Jugador:
    def __init__(self, nombre: str, vida: int, daño: int, velocidad: float):
        self.nombre = nombre
        self.vida = vida
        self.daño = daño
        self.velocidad = velocidad
        self.arma_actual = None
        self.inventario_cartas = []

class PersonajeMenu:
    def __init__(self, id_personaje: str, nombre: str, bonificacion_vida: int, bonificacion_daño: float, bonificacion_velocidad: float, arma_preferida: str, desbloqueado: bool):
        self.id_personaje = id_personaje
        self.nombre = nombre
        self.bonificacion_vida = bonificacion_vida
        self.bonificacion_daño = bonificacion_daño
        self.bonificacion_velocidad = bonificacion_velocidad
        self.arma_preferida = arma_preferida
        self.desbloqueado = desbloqueado

class Arma:
    def __init__(self, nombre: str, tipo: str, daño_base: int, cadencia: float):
        self.nombre = nombre
        self.tipo = tipo # Escopeta, Minigun, Lanzallamas, Lanzagranadas
        self.daño_base = daño_base
        self.cadencia = cadencia

class Tragaperras:
    def __init__(self):
        self.armas_disponibles = ["Escopeta", "Minigun", "Lanzallamas", "Lanzagranadas"]

    def girar(self) -> Arma:
        # Lógica para seleccionar arma aleatoria
        pass

class Tienda:
    def __init__(self):
        self.cartas_mejora = [] # Estilo Balatro
        self.cartas_tarot = [] # Buenas, Malas, 50-50

    def mostrar_cartas_mejora(self):
        pass

    def seleccionar_tarot(self) -> "CartaTarot":
        pass

class CartaMejora:
    def __init__(self, titulo: str, descripcion: str, tipo_mejora: str, valor: float):
        self.titulo = titulo
        self.descripcion = descripcion
        self.tipo_mejora = tipo_mejora # Vida, Daño, etc.
        self.valor = valor

class CartaTarot:
    def __init__(self, nombre: str, efecto: str, tipo_efecto: str, probabilidad: float):
        self.nombre = nombre
        self.efecto = efecto # "doble daño", "mitad de daño", etc.
        self.tipo_efecto = tipo_efecto # BUENA, MALA, 50-50
        self.probabilidad = probabilidad

class Enemigo:
    def __init__(self, tipo: str, vida: int, daño: int, es_jefe: bool):
        self.tipo = tipo # Normal o Jefe
        self.vida = vida
        self.daño = daño
        self.es_jefe = es_jefe