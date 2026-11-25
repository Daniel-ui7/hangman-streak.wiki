# Diagrama de Clases - Hangman Streak

A continuación se presenta la arquitectura técnica del sistema dividida por paquetes (*namespaces*) aplicando los patrones **DAO**, **DTO** y separación de responsabilidades:

```mermaid
classDiagram
    direction TB

    namespace conexion {
        class ConexionH2 {
            - String URL
            - String USER
            - String PASSWORD
            + obtenerConexion() Connection
            + inicializarBaseDeDatos() void
        }
    }

    namespace dto {
        class JugadorDTO {
            - int id
            - String nombre
            + JugadorDTO()
            + JugadorDTO(int, String)
            + JugadorDTO(String)
            + obtenerId() int
            + establecerId(int) void
            + obtenerNombre() String
            + establecerNombre(String) void
        }
        class PalabraDTO {
            - int id
            - String palabra
            - String categoria
            - String dificultad
            + PalabraDTO()
            + PalabraDTO(int, String, String, String)
            + PalabraDTO(String, String, String)
            + obtenerId() int
            + establecerId(int) void
            + obtenerPalabra() String
            + establecerPalabra(String) void
            + obtenerCategoria() String
            + establecerCategoria(String) void
            + obtenerDificultad() String
            + establecerDificultad(String) void
        }
        class PartidaDTO {
            - int id
            - int jugadorId
            - String palabra
            - int errores
            - String resultado
            - int puntaje
            - LocalDateTime fecha
            + PartidaDTO()
            + PartidaDTO(int, String, int, String, int)
            + obtener/establecer()
        }
        class RankingDTO {
            - int posicion
            - String nombreJugador
            - int puntaje
            - LocalDateTime fecha
            + RankingDTO()
            + RankingDTO(int, String, int, LocalDateTime)
            + obtener/establecer()
        }
    }

    namespace dao {
        class JugadorDAO {
            <<interface>>
            + guardar(JugadorDTO) boolean
            + buscarPorNombre(String) JugadorDTO
            + listarTodos() List~JugadorDTO~
        }
        class PalabraDAO {
            <<interface>>
            + obtenerAlAzar(String, String) PalabraDTO
            + agregar(PalabraDTO) boolean
            + listar() List~PalabraDTO~
        }
        class PartidaDAO {
            <<interface>>
            + guardar(PartidaDTO) boolean
            + obtenerHistorialPorJugador(int) List~PartidaDTO~
            + obtenerRanking() List~RankingDTO~
        }
        class JugadorDAOJDBC {
            + guardar(JugadorDTO) boolean
            + buscarPorNombre(String) JugadorDTO
            + listarTodos() List~JugadorDTO~
        }
        class PalabraDAOJDBC {
            + obtenerAlAzar(String, String) PalabraDTO
            + agregar(PalabraDTO) boolean
            + listar() List~PalabraDTO~
        }
        class PartidaDAOJDBC {
            + guardar(PartidaDTO) boolean
            + obtenerHistorialPorJugador(int) List~PartidaDTO~
            + obtenerRanking() List~RankingDTO~
        }
    }

    namespace logica {
        class JuegoLogica {
            - JugadorDTO jugadorActual
            - PalabraDTO palabraSecreta
            - Set~Character~ letrasAdivinadas
            - int errores
            - int MAX_ERRORES
            + JuegoLogica(JugadorDTO, PalabraDTO)
            + intentarLetra(char) boolean
            + estaTerminada() boolean
            + esVictoria() boolean
            + calcularPuntaje() int
            + obtenerPalabraEnmascarada() String
        }
        class GestorJuego {
            - JugadorDAO jugadorDAO
            - PalabraDAO palabraDAO
            - PartidaDAO partidaDAO
            + GestorJuego()
            + registrarJugador(String) JugadorDTO
            + seleccionarPalabra(String, String) PalabraDTO
            + finalizarPartida(JuegoLogica) PartidaDTO
            + verRanking() List~RankingDTO~
        }
    }

    namespace ui {
        class MenuConsola {
            - GestorJuego gestorJuego
            - Scanner scanner
            + MenuConsola()
            + iniciar() void
        }
    }

    %% Implementaciones de interfaces DAO
    JugadorDAO <|.. JugadorDAOJDBC : implementa
    PalabraDAO <|.. PalabraDAOJDBC : implementa
    PartidaDAO <|.. PartidaDAOJDBC : implementa

    %% Flujo principal entre capas
    MenuConsola --> GestorJuego
    GestorJuego --> JugadorDAO
    GestorJuego --> PalabraDAO
    GestorJuego --> PartidaDAO
    GestorJuego ..> JuegoLogica : usa

    %% Dependencias hacia los DTO
    JugadorDAO ..> JugadorDTO : usa
    PalabraDAO ..> PalabraDTO : usa
    PartidaDAO ..> PartidaDTO : usa
    PartidaDAO ..> RankingDTO : usa
    JuegoLogica --> JugadorDTO
    JuegoLogica --> PalabraDTO
    GestorJuego ..> PartidaDTO : genera
    GestorJuego ..> RankingDTO : consulta

    %% Conexión a base de datos
    JugadorDAOJDBC ..> ConexionH2 : usa
    PalabraDAOJDBC ..> ConexionH2 : usa
    PartidaDAOJDBC ..> ConexionH2 : usa
```