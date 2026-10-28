# Diagrama de Clases - Hangman Streak

A continuación se muestra la arquitectura en capas del proyecto, estructurada estrictamente por paquetes (`conexion`, `dto`, `dao`, `logica`, `ui`) cumpliendo con el patrón DAO y la separación de responsabilidades.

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
            + getters/setters()
        }

        class PalabraDTO {
            - int id
            - String palabra
            - String categoria
            - String dificultad
            + getters/setters()
        }

        class PartidaDTO {
            - int id
            - int jugadorId
            - String palabra
            - int errores
            - String resultado
            - int puntaje
            - LocalDateTime fecha
            + getters/setters()
        }

        class RankingDTO {
            - int posicion
            - String nombreJugador
            - int puntaje
            - LocalDateTime fecha
            + getters/setters()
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
            - Connection conexion
            + guardar(...)
            + buscarPorNombre(...)
            + listarTodos(...)
        }

        class PalabraDAOJDBC {
            - Connection conexion
            + obtenerAlAzar(...)
            + agregar(...)
            + listar(...)
        }

        class PartidaDAOJDBC {
            - Connection conexion
            + guardar(...)
            + obtenerHistorialPorJugador(...)
            + obtenerRanking(...)
        }

        JugadorDAO <|.. JugadorDAOJDBC : implementa
        PalabraDAO <|.. PalabraDAOJDBC : implementa
        PartidaDAO <|.. PartidaDAOJDBC : implementa
    }

    namespace logica {
        class JuegoLogica {
            - JugadorDTO jugadorActual
            - PalabraDTO palabraSecreta
            - String letrasAdivinadas
            - int errores
            - int MAX_ERRORES = 6
            + iniciarPartida(...)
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
            + registrarJugador(String) JugadorDTO
            + seleccionarPalabra(String, String) PalabraDTO
            + finalizarPartida(JuegoLogica) PartidaDTO
            + verRanking() List~RankingDTO~
        }
    }

    namespace ui {
        class MenuConsola {
            - GestorJuego gestorJuego
            + iniciar() void
        }
    }

    MenuConsola --> GestorJuego
    GestorJuego --> JugadorDAO
    GestorJuego --> PalabraDAO
    GestorJuego --> PartidaDAO
    GestorJuego ..> JuegoLogica : usa
    JugadorDAOJDBC ..> ConexionH2 : usa
    PalabraDAOJDBC ..> ConexionH2 : usa
    PartidaDAOJDBC ..> ConexionH2 : usa