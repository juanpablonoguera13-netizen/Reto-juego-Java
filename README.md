# Reto-juego-Java
Clase Main
package juego21;

public class Juego21 {

    public static void main(String[] args) {
        separador("INICIO DEL JUEGO");

        // Crear jugador en posición (0,0) con 100 de vida, 15 de poder y 0 botiquines
        jugador jugador = new jugador("Héroe", 100, 15, 0, 0, 0);

        // Crear enemigo en posición fija (10,10) con 60 de vida y 10 de poder
        enemigo enemigo = new enemigo("Jefe Oscuro", 60, 10, 10, 10);

        System.out.println("Jugador  → " + jugador);
        System.out.println("Enemigo  → " + enemigo);

        // ─────────────────────────────────────────
        separador("MOVIMIENTO DEL JUGADOR (solo horizontal y vertical)");

        jugador.moverDerecha(5);   // (5, 0)
        jugador.moverArriba(3);    // (5, 3)
        jugador.moverIzquierda(2); // (3, 3)
        jugador.moverAbajo(1);     // (3, 2)
        jugador.moverDerecha(7);   // (10, 2)
        jugador.moverArriba(8);    // (10, 10) ← cerca del enemigo

        System.out.println("\nPosición final del jugador: (" + jugador.getPosicionX()
                + "m, " + jugador.getPosicionY() + "m)");

        // ─────────────────────────────────────────
        separador("RECOLECCIÓN DE BOTIQUINES");

        jugador.recogerBotiquin();
        jugador.recogerBotiquin();
        jugador.recogerBotiquin();
        System.out.println("Estado jugador → " + jugador);

        // ─────────────────────────────────────────
        separador("COMBATE - RONDA 1 (vida enemigo > 30)");

        System.out.println("\nEstado inicial:");
        System.out.println("  " + jugador);
        System.out.println("  " + enemigo);

        // Jugador ataca
        turnoAtaque(jugador, enemigo);
        turnoAtaque(jugador, enemigo);

        // Enemigo contraataca
        turnoAtaque(enemigo, jugador);

        // ─────────────────────────────────────────
        separador("COMBATE - RONDA 2 (acercando vida enemigo a 30 → Primera evolución)");

        turnoAtaque(jugador, enemigo);
        turnoAtaque(jugador, enemigo);
        turnoAtaque(enemigo, jugador);

        // ─────────────────────────────────────────
        separador("USO DE BOTIQUÍN (vida del jugador baja)");

        System.out.println("Vida actual del jugador: " + jugador.getVida());
        jugador.usarBotiquin();
        System.out.println("Estado jugador → " + jugador);

        // ─────────────────────────────────────────
        separador("COMBATE - RONDA 3 (acercando vida enemigo a 10 → Segunda evolución)");

        turnoAtaque(jugador, enemigo);
        turnoAtaque(enemigo, jugador); // El enemigo ya evolucionó, ataca más fuerte

        // ─────────────────────────────────────────
        separador("COMBATE - RONDA 4 (enemigo en segunda evolución, resistente)");

        System.out.println("Nota: Los golpes del jugador se reducen a la mitad en esta fase.\n");

        turnoAtaque(jugador, enemigo);
        turnoAtaque(jugador, enemigo);
        turnoAtaque(enemigo, jugador);

        // ─────────────────────────────────────────
        separador("USAR BOTIQUÍN AUTOMÁTICAMENTE SI LA VIDA ES BAJA");

        if (jugador.necesitaBotiquin()) {
            System.out.println("¡Vida crítica! Usando botiquín automáticamente...");
            jugador.usarBotiquin();
        } else {
            System.out.println("El jugador no necesita botiquín en este momento.");
        }

        // ─────────────────────────────────────────
        separador("INTENTAR MOVER AL ENEMIGO (no debe moverse)");

        enemigo.intentarMover();

        // ─────────────────────────────────────────
        separador("ESTADO FINAL DEL JUEGO");

        System.out.println("Jugador  → " + jugador);
        System.out.println("Enemigo  → " + enemigo);

        System.out.println();
        if (!jugador.estaVivo()) {
            System.out.println("💀 El jugador ha sido derrotado. ¡Game Over!");
        } else if (!enemigo.estaVivo()) {
            System.out.println("🏆 ¡El jugador ha derrotado al Jefe Oscuro! ¡Victoria!");
        } else {
            System.out.println("⚔️  El combate continúa... Ambos siguen en pie.");
        }
    }

    /**
     * Ejecuta un turno de ataque entre dos personajes e imprime el estado.
     */
    private static void turnoAtaque(juego2 atacante, juego2 defensor) {
        System.out.println("\n→ " + atacante.getNombre() + " ataca a " + defensor.getNombre());
        atacante.atacar(defensor);
        System.out.println("  Vida de " + defensor.getNombre() + ": " + defensor.getVida());
    }

    /**
     * Imprime un separador decorativo con título.
     */
    private static void separador(String titulo) {
        System.out.println("\n" + "═".repeat(55));
        System.out.println("  " + titulo);
        System.out.println("═".repeat(55));
    }
    
}





7777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777

Personaje 


package juego21;

//personaje

public class juego2 {
    private String nombre;
    private int vida;
    private int poder;
    private int posicionX;
    private int posicionY;

    // Constructor
    public juego2(String nombre, int vida, int poder, int posicionX, int posicionY) {
        this.nombre = nombre;
        this.vida = vida;
        this.poder = poder;
        this.posicionX = posicionX;
        this.posicionY = posicionY;
    }

    // Getters y Setters
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }

    public int getVida() { return vida; }
    public void setVida(int vida) { this.vida = vida; }

    public int getPoder() { return poder; }
    public void setPoder(int poder) { this.poder = poder; }

    public int getPosicionX() { return posicionX; }
    public void setPosicionX(int posicionX) { this.posicionX = posicionX; }

    public int getPosicionY() { return posicionY; }
    public void setPosicionY(int posicionY) { this.posicionY = posicionY; }

    // Método atacar: inflige daño al personaje objetivo
    public void atacar(juego2 objetivo) {
        objetivo.recibirDanio(this.poder);
    }

    // Método recibirDanio: reduce la vida del personaje
    public void recibirDanio(int danio) {
        this.vida -= danio;
        if (this.vida < 0) this.vida = 0;
    }

    // Verificar si el personaje sigue vivo
    public boolean estaVivo() {
        return this.vida > 0;
    }

    @Override
    public String toString() {
        return nombre + " | Vida: " + vida + " | Poder: " + poder
                + " | Pos: (" + posicionX + "m, " + posicionY + "m)";
    }
}




7777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777

Jugador 



package juego21;


public class jugador extends juego2{
    
    private int botiquines;

    // Constructor
    public jugador(String nombre, int vida, int poder, int posicionX, int posicionY, int botiquines) {
        super(nombre, vida, poder, posicionX, posicionY);
        this.botiquines = botiquines;
    }

    // Getter y Setter
    public int getBotiquines() { return botiquines; }
    public void setBotiquines(int botiquines) { this.botiquines = botiquines; }

    /**
     * Mover hacia arriba (eje Y positivo)
     * @param metros cantidad de metros a moverse
     */
    public void moverArriba(int metros) {
        setPosicionY(getPosicionY() + metros);
        System.out.println(getNombre() + " se movió hacia arriba " + metros + "m. Posición: ("
                + getPosicionX() + "m, " + getPosicionY() + "m)");
    }

    /**
     * Mover hacia abajo (eje Y negativo)
     * @param metros cantidad de metros a moverse
     */
    public void moverAbajo(int metros) {
        setPosicionY(getPosicionY() - metros);
        System.out.println(getNombre() + " se movió hacia abajo " + metros + "m. Posición: ("
                + getPosicionX() + "m, " + getPosicionY() + "m)");
    }

    /**
     * Mover hacia la derecha (eje X positivo)
     * @param metros cantidad de metros a moverse
     */
    public void moverDerecha(int metros) {
        setPosicionX(getPosicionX() + metros);
        System.out.println(getNombre() + " se movió hacia la derecha " + metros + "m. Posición: ("
                + getPosicionX() + "m, " + getPosicionY() + "m)");
    }

    /**
     * Mover hacia la izquierda (eje X negativo)
     * @param metros cantidad de metros a moverse
     */
    public void moverIzquierda(int metros) {
        setPosicionX(getPosicionX() - metros);
        System.out.println(getNombre() + " se movió hacia la izquierda " + metros + "m. Posición: ("
                + getPosicionX() + "m, " + getPosicionY() + "m)");
    }

    /**
     * Recoger un botiquín del mapa
     */
    public void recogerBotiquin() {
        this.botiquines++;
        System.out.println(getNombre() + " recogió un botiquín. Total botiquines: " + botiquines);
    }

    /**
     * Usar un botiquín para recuperar vida (restaura 20 puntos de vida).
     * Solo se puede usar si la vida es menor a 50 y hay botiquines disponibles.
     */
    public void usarBotiquin() {
        if (botiquines > 0) {
            int vidaAntes = getVida();
            setVida(getVida() + 20);
            botiquines--;
            System.out.println(getNombre() + " usó un botiquín. Vida: " + vidaAntes
                    + " → " + getVida() + " | Botiquines restantes: " + botiquines);
        } else {
            System.out.println(getNombre() + " no tiene botiquines disponibles.");
        }
    }

    /**
     * Verificar si el jugador necesita usar botiquín (vida baja)
     * Se considera vida baja cuando está por debajo del 30% de 100
     */
    public boolean necesitaBotiquin() {
        return getVida() < 30 && botiquines > 0;
    }

    @Override
    public String toString() {
        return super.toString() + " | Botiquines: " + botiquines;
    }
}

7777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777

Enemigo 



package juego21;

public class enemigo extends juego2{
    
    private int nivelEvolucion; // 0 = normal, 1 = primera evolución, 2 = segunda evolución

    // Constructor
    public enemigo(String nombre, int vida, int poder, int posicionX, int posicionY) {
        super(nombre, vida, poder, posicionX, posicionY);
        this.nivelEvolucion = 0;
    }

    // Getter y Setter
    public int getNivelEvolucion() { return nivelEvolucion; }
    public void setNivelEvolucion(int nivelEvolucion) { this.nivelEvolucion = nivelEvolucion; }

    /**
     * El enemigo está en posición fija: no puede moverse.
     * Los métodos de movimiento están bloqueados.
     */
    public void intentarMover() {
        System.out.println(getNombre() + " no puede moverse. ¡Está en posición fija!");
    }

    /**
     * Verificar y aplicar evoluciones según la vida actual.
     * Primera evolución: vida <= 30 → poder de daño aumenta 20 puntos.
     * Segunda evolución: vida <= 10 → daño recibido se reduce a la mitad.
     */
    public void verificarEvolucion() {
        if (getVida() <= 10 && nivelEvolucion < 2) {
            nivelEvolucion = 2;
            System.out.println("⚡ ¡" + getNombre() + " ha alcanzado la SEGUNDA EVOLUCIÓN!");
            System.out.println("   → ¡Su cuerpo endurece! El daño recibido se reducirá a la mitad.");
        } else if (getVida() <= 30 && nivelEvolucion < 1) {
            nivelEvolucion = 1;
            setPoder(getPoder() + 20);
            System.out.println("⚡ ¡" + getNombre() + " ha alcanzado la PRIMERA EVOLUCIÓN!");
            System.out.println("   → ¡Su poder de daño aumentó 20 puntos! Poder actual: " + getPoder());
        }
    }

    /**
     * Override de recibirDanio para aplicar la reducción de la segunda evolución.
     * Si está en nivel 2, el daño recibido se reduce a la mitad.
     */
    @Override
    public void recibirDanio(int danio) {
        int danioReal = danio;
        if (nivelEvolucion >= 2) {
            danioReal = danio / 2;
            System.out.println("   [Segunda evolución activa] Daño reducido: " + danio + " → " + danioReal);
        }
        super.recibirDanio(danioReal);
        verificarEvolucion();
    }

    /**
     * El enemigo ataca al jugador usando su poder actual.
     */
    @Override
    public void atacar(juego2 objetivo) {
        System.out.println(getNombre() + " ataca a " + objetivo.getNombre()
                + " con " + getPoder() + " puntos de daño.");
        objetivo.recibirDanio(getPoder());
    }

    @Override
    public String toString() {
        String evolucion = switch (nivelEvolucion) {
            case 1 -> " [EVOLUCIÓN 1 - Mayor daño]";
            case 2 -> " [EVOLUCIÓN 2 - Alta resistencia]";
            default -> " [Normal]";
        };
        return super.toString() + evolucion;
    }
}

