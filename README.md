# NUMARY
JUST A SILLY GAME 


import time
import os
import numpy as np

class Celda:
   def __init__(self,fila,columna,valor):
      self.fila=fila
      self.columna=columna
      self.valor=valor
   def es_numero(self):
    return self.valor > 0
   def es_vacio(self):
    return self.valor == 0

##Tablero

class Tablero:
  def __init__(self,datos):
      self.matriz = np.array(datos)
      self.filas = self.matriz.shape[0]
      self.columnas = self.matriz.shape[1]
  def obtener(self, f,c):
    return Celda(f, c, int(self.matriz[f, c]))
  def son_adyacentes(self, celda1, celda2):
    distancia = abs(celda1.fila - celda2.fila) + abs(celda1.columna - celda2.columna)
    return distancia == 1
  def total_Celdas(self):
    return int(self.matriz.size)
  def cantidad_numeros(self):
    return int(np.count_nonzero(self.matriz))
  def cantidad_vacios(self):
    return int(np.sum(self.matriz == 0))



##puzzle

class Puzzle:
  NIVELES = [
      {
          "nombre":"Nivel 1 - facil (4x4)",
          "tablero":[
              [3, 0, 0, 0],
              [0, 1, 0, 1],
              [1, 0, 1, 0],
              [0, 1, 0, 1],
          ]
      },

      {
          "nombre":"Nivel 2 - facil (5x5)",
          "tablero":[
              [4, 0, 0, 0, 0],
              [0, 0, 2, 0, 1],
              [2, 0, 0, 1, 0],
              [0, 1, 0, 0, 2],
              [1, 0, 2, 0, 0],
          ]
      },

      {
          "nombre":"Nivel 3 - facil (6x6)",
          "tablero":[
              [1, 0, 2, 0, 0, 1],
              [0, 1, 0, 0, 2, 0],
              [2, 0, 1, 0, 2, 0],
              [0, 1, 0, 2, 0, 1],
              [1, 0, 2, 0, 1, 0],
              [0, 2, 0, 1, 0, 2],
          ]
      },
  ]

  def __init__ (self,indice):
    nivel = self.NIVELES[indice]
    self.nombre = nivel["nombre"]
    self.tablero = Tablero(nivel["tablero"])



##validacion

class validacion:
  def validar(self,celda,visitadas,fase,restantes,ultima,tablero):
    if (celda.fila,celda.columna) in visitadas:
      return False, "Esa celda ya fue seleccionada"

    if fase == "numero":
     if celda.es_vacio():
        return False, "Debes elegir un numero"
     if ultima and not tablero.son_adyacentes(celda, ultima): # Changed 'Celda' to 'celda'
       return False,"El numero debe estar al lado del ultimo bloque"
     return True,f"Numero{celda.valor}seleccionado."

    if fase == "vacio":
      if celda.es_numero(): # Changed 'Celda' to 'celda'
        return False, f"debes elegir un bloque vacio(faltan{restantes})."
      if ultima and not tablero.son_adyacentes(celda,ultima): # Changed 'delda' to 'celda'
        return False, "El vacio debe estar al lado del ultimo bloque."
      return True, "Bloque vacio seleccionado"

from concurrent.futures import CancelledError
class EstadoJuego:
  def __init__(self, puzzle):
      self.puzzle = puzzle
      self.tablero = puzzle.tablero
      self.validador = validacion()
      self.matriz_visitadas = np.zeros(
          (self.tablero.filas, self.tablero.columnas), dtype=int
      )
      self.historial = []
      self.fase = "numero"
      self.restantes = 0
      self.ultima = None
      self.mensaje = "selecciona el primer numero"
      self.ganaste = False
      self.movimientos = 0
      self.inicio = time.time()

  def visitadas(self):
    posiciones = np.argwhere(self.matriz_visitadas == 1)
    return set(map(tuple,posiciones))
  def seleccionar(self, f, c): # Renamed from 'selecionador' to 'seleccionar'
      celda = self.tablero.obtener(f,c)
      ok, mensaje = self.validador.validar(celda, self.visitadas(),
      self.fase,self.restantes,self.ultima,self.tablero

      )
      self.mensaje = mensaje
      if not ok:
        return False
      self.matriz_visitadas[f, c] = 1
      self.historial.append((f, c))
      self.ultima = celda
      self.movimientos += 1
      if self.fase == "numero":
        self.restantes = celda.valor
        self.fase = "vacio"
      else:
        self.restantes -= 1
      if self.restantes == 0:
        self.fase = "numero"
      if int (np.sum(self.matriz_visitadas)) == self.tablero.total_Celdas():
        self.ganaste = True
        self.mensaje = "Ganaste"

  def deshacer(self):
      if not self.historial:
        self.mensaje = "No hay movimientos para deshacer"
        return
      f, c = self.historial.pop()
      self.matriz_visitadas[f, c] = 0
      self.movimientos -= 1
      self._reconstruir()
      self.mensaje = "Movimiento deshecho"

  def reiniciar(self):
    self. __init__(self.puzzle)
    self.mensaje = "puzzle reiniciado."

  def _reconstruir(self):
    self.fase = "numero"
    self.restantes = 0
    self.ultima = None
    for f ,c in self.historial:
      celda = self.tablero.obtener(f,c)
      if celda.es_numero():
        self.restantes = celda.valor
        self.ultima = celda
        self.fase = "vacio"
      else:
        self.restantes -=1
        self.ultima = celda
      if self.restantes == 0:
          self.fase = "numero"

  def progreso(self):
      return int(np.sum(self.matriz_visitadas) / self.tablero.total_Celdas() * 100)

  def tiempo(self):
    return int(time.time() - self.inicio)


class Pantalla:
    def limpiar(self):
        os.system("cls" if os.name == "nt" else "clear")

    def dibujar(self, estado):
        self.limpiar()
        t = estado.tablero
        visitadas = estado.visitadas()

        print(f"\n  NUMARI - {estado.puzzle.nombre}")
        print(f"  Numeros: {t.cantidad_numeros()}  |  Vacios: {t.cantidad_vacios()}")
        print()

        print("     ", end="")
        for c in range(t.columnas):
            print(f"  {c} ", end="")
        print()
        print("    +" + "---+" * t.columnas)

        for f in range(t.filas):
            print(f"  {f} |", end="")
            for c in range(t.columnas):
                celda = t.obtener(f, c)
                visitada = (f, c) in visitadas
                es_ultima = (estado.ultima and
                             estado.ultima.fila == f and
                             estado.ultima.columna == c)

                if es_ultima:
                    simbolo = f"[{celda.valor}]" if celda.es_numero() else "[*]"
                elif visitada and celda.es_numero():
                    simbolo = f"({celda.valor})"
                elif visitada:
                    simbolo = " v "
                elif celda.es_numero():
                    simbolo = f" {celda.valor} "
                else:
                    simbolo = " . "

                print(simbolo + "|", end="")
            print()
            print("    +" + "---+" * t.columnas)

        print()
        print(f"  Fase       : {'Elige un NUMERO' if estado.fase == 'numero' else f'Elige {estado.restantes} vacio(s)'}")
        print(f"  Progreso   : {estado.progreso()}%")
        print(f"  Movimientos: {estado.movimientos}  |  Tiempo: {estado.tiempo()}s")
        print(f"  Mensaje    : {estado.mensaje}")
        print()
        print("  Comandos: fila columna | d=deshacer | r=reiniciar | s=salir")
        print()

class Controlador:
    def __init__(self, estado, pantalla):
        self.estado = estado
        self.pantalla = pantalla

    def iniciar(self):
        while not self.estado.ganaste:
            self.pantalla.dibujar(self.estado)
            entrada = input("  > ").strip().lower()

            if entrada == "s":
                break
            elif entrada == "d":
                self.estado.deshacer()
            elif entrada == "r":
                self.estado.reiniciar()
            else:
                partes = entrada.split()
                if len(partes) == 2:
                    try:
                        f = int(partes[0])
                        c = int(partes[1])
                        t = self.estado.tablero
                        if 0 <= f < t.filas and 0 <= c < t.columnas:
                            self.estado.seleccionar(f, c)
                        else:
                            self.estado.mensaje = "Coordenadas fuera del tablero."
                    except ValueError:
                        self.estado.mensaje = "Ingresa fila y columna como numeros."
                else:
                    self.estado.mensaje = "Formato incorrecto. Ejemplo: 0 2"

        if self.estado.ganaste:
            self.pantalla.dibujar(self.estado)
            print(f"  Completado en {self.estado.movimientos} movimientos"
                  f" y {self.estado.tiempo()} segundos!")
            input("  Presiona Enter para continuar...")

class Puntajes:
    def __init__(self):
        self.nombres = []
        self.movimientos = np.array([], dtype=int)
        self.tiempos = np.array([], dtype=int)

    def guardar(self, estado):
        if estado.ganaste:
            self.nombres.append(estado.puzzle.nombre)
            self.movimientos = np.append(self.movimientos, estado.movimientos)
            self.tiempos = np.append(self.tiempos, estado.tiempo())

    def mostrar(self):
        if len(self.nombres) == 0:
            print("  Sin partidas completadas aun.")
            return
        print(f"\n  {'PUZZLE':<30} {'MOVS':>6} {'TIEMPO':>8}")
        print("  " + "-" * 46)
        for i, nombre in enumerate(self.nombres):
            print(f"  {nombre:<30} {self.movimientos[i]:>6} {self.tiempos[i]:>7}s")
        print()
        print(f"  Promedio movimientos : {np.mean(self.movimientos):.1f}")
        print(f"  Promedio tiempo      : {np.mean(self.tiempos):.1f}s")
        print(f"  Mejor tiempo         : {np.min(self.tiempos)}s")
        print()

# ============================================================
# BLOQUE 9: Juego
# ============================================================
class Juego:
    def __init__(self):
        self.puntajes = Puntajes()
        self.pantalla = Pantalla()

    def jugar(self, indice):
        nivel_puzzle = Puzzle(indice)
        estado = EstadoJuego(nivel_puzzle)
        controlador = Controlador(estado, self.pantalla)
        controlador.iniciar()
        self.puntajes.guardar(estado)

    def menu(self):
        while True:
            os.system("cls" if os.name == "nt" else "clear")
            print("\n  ==================")
            print("       NUMARI")
            print("  ==================\n")
            for i, nivel in enumerate(Puzzle.NIVELES):
                print(f"  {i+1}. {nivel['nombre']}")
            print("  p. Ver puntajes")
            print("  s. Salir\n")

            opcion = input("  Elige una opcion: ").strip().lower()

            if opcion == "s":
                print("\n  Hasta luego!\n")
                break
            elif opcion == "p":
                os.system("cls" if os.name == "nt" else "clear")
                self.puntajes.mostrar()
                input("  Presiona Enter para volver...")
            elif opcion in ("1", "2", "3"):
                self.jugar(int(opcion) - 1)
            else:
                print("  Opcion no valida.")



juego = Juego()
juego.menu()
                
