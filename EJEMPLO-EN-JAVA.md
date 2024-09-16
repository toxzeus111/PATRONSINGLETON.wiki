// Clase Singleton en Java
public class Singleton {

    // La única instancia de la clase
    private static Singleton instanciaUnica;

    // Constructor privado para evitar instanciación desde fuera
    private Singleton() {}

    // Método para obtener la instancia única
    public static Singleton obtenerInstancia() {
        if (instanciaUnica == null) {
            instanciaUnica = new Singleton();
        }
        return instanciaUnica;
    }

    // Método de ejemplo
    public void mostrarMensaje() {
        System.out.println("Hola, soy un Singleton!");
    }
}

// Clase principal para probar el Singleton
public class Main {
    public static void main(String[] args) {
        Singleton singleton1 = Singleton.obtenerInstancia();
        Singleton singleton2 = Singleton.obtenerInstancia();

        // Comprobamos que ambas referencias apuntan al mismo objeto
        System.out.println(singleton1 == singleton2); // Debe mostrar "true"

        singleton1.mostrarMensaje();
    }
}