## CrearUsuarioAdministrador
package activities;

import android.content.Intent;
import android.os.Bundle;
import android.text.TextUtils;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.Toast;

import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

import com.example.socialab2.R;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;

import models.User;
import ui.Login;

// Clase CrearUsuarioAdmin: pantalla de creación de usuarios administrativos en la aplicación Android
public class CrearUsuarioAdmin extends AppCompatActivity {

    private FirebaseAuth mAuth; // Autenticación de Firebase
    private DatabaseReference databaseReference; // Referencia a la base de datos Firebase
    private Button btn_crear, btn_volver; // Botones para crear usuario y volver al menú
    private EditText et_nombre, et_apellido, et_Rut, et_direccion, et_numeroCasa, et_comuna, et_region, et_telefono, et_password, et_confirmPassword, et_correo; // Campos de entrada de datos del usuario
    private RadioGroup rgGrupoTipo; // Grupo de botones radiales para seleccionar el tipo de usuario
    private RadioButton rb_administrador, rb_usuario; // Opciones de tipo de usuario

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.crearusuarioadministrador);

        mAuth = FirebaseAuth.getInstance(); // Inicializa la autenticación de Firebase

        // Configura la base de datos de Firebase y obtiene una referencia a "users"
        FirebaseDatabase database = FirebaseDatabase.getInstance();
        databaseReference = database.getReference("users");

        // Asigna referencias a los elementos del layout
        btn_crear = findViewById(R.id.btn_crear);
        btn_volver = findViewById(R.id.btn_volver);
        et_nombre = findViewById(R.id.et_nombre);
        et_apellido = findViewById(R.id.et_apellido);
        et_Rut = findViewById(R.id.et_Rut);
        et_numeroCasa = findViewById(R.id.et_numeroCasa);
        et_comuna = findViewById(R.id.et_comuna);
        et_region = findViewById(R.id.et_region);
        et_telefono = findViewById(R.id.et_telefono);
        et_password = findViewById(R.id.et_password);
        et_confirmPassword = findViewById(R.id.et_confirmPassword);
        et_correo = findViewById(R.id.et_correo);
        rgGrupoTipo = findViewById(R.id.rgGrupoTipo);
        rb_administrador = findViewById(R.id.rb_administrador);
        rb_usuario = findViewById(R.id.rb_usuario);

        // Configura el botón "Crear" con un evento de click
        btn_crear.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Recupera datos del formulario
                String nombre = et_nombre.getText().toString();
                String apellido = et_apellido.getText().toString();
                String rut = et_Rut.getText().toString();
                String direccion = et_direccion.getText().toString();
                String numeroCasa = et_numeroCasa.getText().toString();
                String comuna = et_comuna.getText().toString();
                String region = et_region.getText().toString();
                String telefono = et_telefono.getText().toString();
                String password = et_password.getText().toString();
                String confirmPassword = et_confirmPassword.getText().toString();
                String correo = et_correo.getText().toString();

                // Verifica si se ha seleccionado un tipo de usuario
                int idTipoUsuario = rgGrupoTipo.getCheckedRadioButtonId();
                if (idTipoUsuario == -1) {
                    Toast.makeText(CrearUsuarioAdmin.this, "Por favor, selecciona el tipo de usuario", Toast.LENGTH_SHORT).show();
                    return;
                }
                RadioButton rbChecked = findViewById(idTipoUsuario);
                String tipoUsuario = rbChecked.getText().toString();

                // Llama a la función para guardar los datos del usuario
                guardarUsuario(correo, password, confirmPassword, nombre, apellido, rut, direccion, numeroCasa, comuna, region, telefono, tipoUsuario);
            }
        });

        // Configura el botón "Volver" para finalizar la actividad
        btn_volver.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                volver();
            }
        });
    }

    // Función guardarUsuario: valida los datos y crea una cuenta de usuario
    private void guardarUsuario(String email, String password, String confirmPassword, String nombre, String apellido, String rut, String direccion, String numeroCasa, String comuna, String region, String telefono, String tipoUsuario) {
        // Verifica campos vacíos
        if (TextUtils.isEmpty(nombre) || TextUtils.isEmpty(email) || TextUtils.isEmpty(password) || TextUtils.isEmpty(confirmPassword)) {
            Toast.makeText(CrearUsuarioAdmin.this, "Por favor, complete todos los campos", Toast.LENGTH_SHORT).show();
            return;
        }

        // Verifica la validez del RUT
        if (!validarRut(rut)) {
            return;
        }

        // Verifica que el correo sea de Gmail
        if (!email.endsWith("@gmail.com")) {
            Toast.makeText(CrearUsuarioAdmin.this, "Ingrese un correo Gmail válido", Toast.LENGTH_SHORT).show();
            return;
        }

        // Verifica que las contraseñas coincidan y tengan al menos 6 caracteres
        if (password.length() < 6 || !password.equals(confirmPassword)) {
            Toast.makeText(CrearUsuarioAdmin.this, "Las contraseñas no coinciden o son menores a 6 caracteres", Toast.LENGTH_SHORT).show();
            return;
        }

        // Registra al usuario en Firebase Authentication
        registerUser(email, password, tipoUsuario);
    }

    // Función registerUser: registra el usuario en Firebase Authentication y almacena datos adicionales
    private void registerUser(String email, String password, String tipoUsuario) {
        mAuth.createUserWithEmailAndPassword(email, password)
                .addOnCompleteListener(this, task -> {
                    if (task.isSuccessful()) {
                        // Obtiene el usuario actual de Firebase y guarda los datos adicionales
                        FirebaseUser user = mAuth.getCurrentUser();
                        guardarDatosAdicionales(user, tipoUsuario);
                    } else {
                        // Muestra mensaje en caso de error
                        Toast.makeText(CrearUsuarioAdmin.this, "Error en el registro: " + task.getException().getMessage(), Toast.LENGTH_SHORT).show();
                    }
                });
    }

    // Función validarRut: verifica la validez del RUT
    private boolean validarRut(String rut) {
        rut = rut.replace(".", "").replace("-", "");
        if (rut.length() < 2) {
            Toast.makeText(CrearUsuarioAdmin.this, "El RUT es demasiado corto", Toast.LENGTH_SHORT).show();
            return false;
        }

        // Separa el cuerpo del RUT y el dígito verificador (DV)
        String rutCuerpo = rut.substring(0, rut.length() - 1);
        char dv = rut.charAt(rut.length() - 1);

        // Convierte el cuerpo del RUT a entero
        int rutNumero;
        try {
            rutNumero = Integer.parseInt(rutCuerpo);
        } catch (NumberFormatException e) {
            Toast.makeText(CrearUsuarioAdmin.this, "El RUT contiene caracteres no válidos", Toast.LENGTH_SHORT).show();
            return false;
        }

        // Calcula el DV y lo compara con el ingresado
        int m = 0, s = 1;
        while (rutNumero != 0) {
            s = (s + rutNumero % 10 * (9 - m++ % 6)) % 11;
            rutNumero /= 10;
        }

        char dvCalculado = (s > 0) ? (char) (s + 47) : 'K';
        if (dvCalculado == dv) {
            return true;
        } else {
            Toast.makeText(CrearUsuarioAdmin.this, "El dígito verificador es incorrecto", Toast.LENGTH_SHORT).show();
            return false;
        }
    }

    // Función guardarDatosAdicionales: guarda la información adicional del usuario en Firebase Database
    private void guardarDatosAdicionales(FirebaseUser user, String tipoUsuario) {
        if (user == null) {
            Toast.makeText(CrearUsuarioAdmin.this, "Usuario no autenticado", Toast.LENGTH_SHORT).show();
            return;
        }

        // Obtiene datos del formulario
        String id = user.getUid();
        String nombre = et_nombre.getText().toString();
        String apellido = et_apellido.getText().toString();
        String rut = et_Rut.getText().toString();
        String direccion = et_direccion.getText().toString();
        String numeroCasa = et_numeroCasa.getText().toString();
        String comuna = et_comuna.getText().toString();
        String region = et_region.getText().toString();
        String telefono = et_telefono.getText().toString();
        String correo = et_correo.getText().toString();
        String specialization = "N/A"; // Campo adicional (se puede personalizar)

        // Crea el objeto User y lo guarda en la base de datos
        User usuario = new User(id, nombre, apellido, rut, direccion, numeroCasa, comuna, region, telefono, correo, tipoUsuario, specialization);
        databaseReference.child(id).setValue(usuario)
                .addOnCompleteListener(task -> {
                    if (task.isSuccessful()) {
                        Toast.makeText(CrearUsuarioAdmin.this, "Datos guardados exitosamente", Toast.LENGTH_SHORT).show();
                        volver();
                    } else {
                        Toast.makeText(CrearUsuarioAdmin.this, "Error al guardar datos: " + task.getException().getMessage(), Toast.LENGTH_SHORT).show();
                    }
                });
    }

    // Función volver: finaliza la actividad y vuelve al menú principal
    private void volver() {
        finish();
    }
}

#

## EditarAdministrador
package activities;

import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.TableLayout;
import android.widget.TableRow;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

import com.example.socialab2.R;

import androidx.annotation.NonNull;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.Query;
import com.google.firebase.database.ValueEventListener;

import java.util.HashMap;
import java.util.Map;

import models.User;

public class EditarAdmin extends AppCompatActivity {

    // Declaración de variables para los campos de entrada, botones y otros elementos de la interfaz
    private EditText et_nombre, et_apellido, et_Rut, et_calle, et_numeroCasa, et_comuna, et_region, et_telefono, et_correo, et_correo_buscar;
    private RadioGroup rgGrupoTipo;
    private RadioButton rb_administrador, rb_usuario, rb_entrenador, rb_empresa;
    private Button btn_editar, btn_volver, btnBuscar;
    private DatabaseReference databaseReference;
    private TableLayout tableUsuarios;
    private String usuarioId;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.editaradministrador);

        // Inicialización de vistas y referencias de Firebase
        tableUsuarios = findViewById(R.id.tableUsuarios);
        et_correo_buscar = findViewById(R.id.et_correo_buscar);
        et_nombre = findViewById(R.id.et_nombre);
        et_apellido = findViewById(R.id.et_apellido);
        et_Rut = findViewById(R.id.et_Rut);
        et_calle = findViewById(R.id.et_calle);
        et_numeroCasa = findViewById(R.id.et_numeroCasa);
        et_comuna = findViewById(R.id.et_comuna);
        et_region = findViewById(R.id.et_region);
        et_telefono = findViewById(R.id.et_telefono);
        et_correo = findViewById(R.id.et_correo);
        rgGrupoTipo = findViewById(R.id.rgGrupoTipo);
        rb_administrador = findViewById(R.id.rb_administrador);
        rb_usuario = findViewById(R.id.rb_usuario);
        rb_empresa = findViewById(R.id.rb_empresa);
        rb_entrenador = findViewById(R.id.rb_entrenador);
        btn_editar = findViewById(R.id.btn_editar);
        btn_volver = findViewById(R.id.btn_volver);
        btnBuscar = findViewById(R.id.btnBuscar);

        // Referencia a la base de datos en Firebase
        databaseReference = FirebaseDatabase.getInstance().getReference("usuarios");

        // Carga todos los usuarios en la tabla al iniciar la actividad
        cargarUsuariosEnTabla();

        // Configuración de botones para buscar y editar usuario
        btnBuscar.setOnClickListener(view -> cargarUsuarioPorCorreo(et_correo_buscar.getText().toString().trim()));
        btn_editar.setOnClickListener(view -> editarUsuario());
        btn_volver.setOnClickListener(view -> volver());
    }

    // Método para cargar todos los usuarios en una tabla
    private void cargarUsuariosEnTabla() {
        databaseReference.addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                tableUsuarios.removeAllViews(); // Limpia la tabla antes de cargar datos nuevos

                for (DataSnapshot usuarioSnapshot : dataSnapshot.getChildren()) {
                    User usuario = usuarioSnapshot.getValue(User.class);
                    if (usuario != null) {
                        TableRow row = new TableRow(EditarAdmin.this);
                        TextView tvCorreo = new TextView(EditarAdmin.this);
                        tvCorreo.setText(usuario.getMail());
                        tvCorreo.setPadding(8, 8, 8, 8);
                        row.addView(tvCorreo);

                        // Añade la fila a la tabla de usuarios
                        tableUsuarios.addView(row);

                        // Configura un listener para cada fila para cargar los datos del usuario al hacer clic
                        row.setOnClickListener(v -> cargarDatosUsuarioEnCampos(usuarioSnapshot.getKey(), usuario));
                    }
                }
            }

            @Override
            public void onCancelled(@NonNull DatabaseError databaseError) {
                // Muestra un mensaje de error si la carga de usuarios falla
                Toast.makeText(EditarAdmin.this, "Error al cargar los usuarios: " + databaseError.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
    }

    // Método para cargar los datos de un usuario en los campos de edición
    private void cargarDatosUsuarioEnCampos(String id, User usuario) {
        usuarioId = id; // Guarda el ID del usuario actual
        et_nombre.setText(usuario.getName());
        et_apellido.setText(usuario.getLastName());
        et_Rut.setText(usuario.getRut());
        et_calle.setText(usuario.getStreet());
        et_numeroCasa.setText(usuario.getnHome());
        et_comuna.setText(usuario.getCommune());
        et_region.setText(usuario.getRegion());
        et_telefono.setText(usuario.getPhone());
        et_correo.setText(usuario.getMail());

        // Selecciona el tipo de usuario en el RadioGroup
        if ("usuario".equals(usuario.getUserType())) {
            rgGrupoTipo.check(R.id.rb_usuario);
        } else if ("tecnico".equals(usuario.getUserType())) {
            rgGrupoTipo.check(R.id.rb_entrenador);
        } else if ("empresa".equals(usuario.getUserType())) {
            rgGrupoTipo.check(R.id.rb_empresa);
        } else if ("administrador".equals(usuario.getUserType())) {
            rgGrupoTipo.check(R.id.rb_administrador);
        }
    }

    // Método para buscar un usuario por su correo electrónico
    private void cargarUsuarioPorCorreo(String correo) {
        if (!correo.isEmpty()) {
            Query query = databaseReference.orderByChild("mail").equalTo(correo);
            query.addListenerForSingleValueEvent(new ValueEventListener() {
                @Override
                public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                    if (dataSnapshot.exists()) {
                        for (DataSnapshot usuarioSnapshot : dataSnapshot.getChildren()) {
                            User usuario = usuarioSnapshot.getValue(User.class);
                            cargarDatosUsuarioEnCampos(usuarioSnapshot.getKey(), usuario);
                        }
                    } else {
                        Toast.makeText(EditarAdmin.this, "Usuario no encontrado.", Toast.LENGTH_SHORT).show();
                    }
                }

                @Override
                public void onCancelled(@NonNull DatabaseError databaseError) {
                    // Muestra un mensaje de error si falla la búsqueda
                    Toast.makeText(EditarAdmin.this, "Error al cargar el usuario: " + databaseError.getMessage(), Toast.LENGTH_SHORT).show();
                }
            });
        } else {
            // Muestra un mensaje si el campo de correo está vacío
            Toast.makeText(this, "Por favor, introduce un correo.", Toast.LENGTH_SHORT).show();
        }
    }

    // Método para editar los datos de un usuario en la base de datos
    private void editarUsuario() {
        if (usuarioId != null) {
            // Obtiene los valores de los campos de entrada
            String nombre = et_nombre.getText().toString().trim();
            String apellido = et_apellido.getText().toString().trim();
            String rut = et_Rut.getText().toString().trim();
            String calle = et_calle.getText().toString().trim();
            String numeroCasa = et_numeroCasa.getText().toString().trim();
            String comuna = et_comuna.getText().toString().trim();
            String region = et_region.getText().toString().trim();
            String telefono = et_telefono.getText().toString().trim();
            String correo = et_correo.getText().toString().trim();

            // Guarda el tipo de usuario seleccionado en el RadioGroup
            String tipoUsuario;
            if (rgGrupoTipo.getCheckedRadioButtonId() == R.id.rb_usuario) {
                tipoUsuario = "usuario";
            } else if (rgGrupoTipo.getCheckedRadioButtonId() == R.id.rb_entrenador) {
                tipoUsuario = "tecnico";
            } else if (rgGrupoTipo.getCheckedRadioButtonId() == R.id.rb_empresa) {
                tipoUsuario = "empresa";
            } else {
                tipoUsuario = "administrador";
            }

            // Crea un mapa de valores actualizados del usuario
            Map<String, Object> usuarioUpdates = new HashMap<>();
            usuarioUpdates.put("name", nombre);
            usuarioUpdates.put("lastName", apellido);
            usuarioUpdates.put("rut", rut);
            usuarioUpdates.put("street", calle);
            usuarioUpdates.put("nHome", numeroCasa);
            usuarioUpdates.put("commune", comuna);
            usuarioUpdates.put("region", region);
            usuarioUpdates.put("phone", telefono);
            usuarioUpdates.put("mail", correo);
            usuarioUpdates.put("userType", tipoUsuario);

            // Actualiza el usuario en Firebase
            databaseReference.child(usuarioId).updateChildren(usuarioUpdates)
                    .addOnCompleteListener(task -> {
                        if (task.isSuccessful()) {
                            Toast.makeText(EditarAdmin.this, "Usuario actualizado exitosamente.", Toast.LENGTH_SHORT).show();
                        } else {
                            Toast.makeText(EditarAdmin.this, "Error al actualizar el usuario.", Toast.LENGTH_SHORT).show();
                        }
                    });
        } else {
            Toast.makeText(this, "Por favor, selecciona un usuario.", Toast.LENGTH_SHORT).show();
        }
    }

    // Método para volver a la actividad anterior
    private void volver() {
        finish();
    }
}

#

## Eliminar administrador
// Paquete de la actividad
package activities;

// Importación de librerías de Android para gestionar la interfaz de usuario y funcionalidades del sistema
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TableLayout;
import android.widget.TableRow;
import android.widget.TextView;
import android.widget.Toast;

// Importación de bibliotecas de soporte para manejar compatibilidad y anotaciones
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;

// Importación de recursos propios y Firebase para autenticación, base de datos y funciones en la nube
import com.example.socialab2.R;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.functions.FirebaseFunctions;

import java.util.Collections;

// Definición de la clase EliminarAdmin que extiende AppCompatActivity para representar una actividad de Android
public class EliminarAdmin extends AppCompatActivity {

    // Declaración de los componentes de la interfaz y referencias a Firebase
    private Button btnEliminarAdmin, btnVolver;
    private EditText et_correo;
    private DatabaseReference databaseReference;
    private TableLayout tbl_eliminar_administradores;
    private FirebaseAuth auth;

    // Método onCreate que se ejecuta cuando la actividad es creada
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Asigna el layout XML para la actividad
        setContentView(R.layout.eliminaradministrador);

        // Inicializa los componentes de la interfaz gráfica
        btnEliminarAdmin = findViewById(R.id.btnEliminarAdmin);
        btnVolver = findViewById(R.id.btnVolver);
        et_correo = findViewById(R.id.et_correo);
        tbl_eliminar_administradores = findViewById(R.id.tbl_eliminar_administradores);

        // Inicializa la referencia a la base de datos de Firebase en la ubicación "usuarios"
        databaseReference = FirebaseDatabase.getInstance().getReference("usuarios");

        // Inicializa la instancia de autenticación de Firebase
        auth = FirebaseAuth.getInstance();

        // Carga los correos de los usuarios administrativos en la interfaz
        cargarCorreos();

        // Configura el listener para el botón de eliminar administrador
        btnEliminarAdmin.setOnClickListener(view -> {
            // Obtiene el texto ingresado en el campo de correo y lo valida
            String correo = et_correo.getText().toString().trim();
            if (!correo.isEmpty()) {
                // Llama al método para eliminar el usuario si el campo no está vacío
                eliminarUsuarioPorCorreo(correo);
            } else {
                // Muestra un mensaje si el campo de correo está vacío
                Toast.makeText(EliminarAdmin.this, "Por favor, introduce un correo.", Toast.LENGTH_SHORT).show();
            }
        });

        // Configura el listener para el botón de volver, que termina la actividad
        btnVolver.setOnClickListener(view -> finish());
    }

    // Método para cargar los correos de los administradores en la tabla
    private void cargarCorreos() {
        // Limpia todas las filas de la tabla antes de cargar datos
        tbl_eliminar_administradores.removeAllViews();

        // Agrega un listener para obtener una sola vez los datos de la referencia de "usuarios"
        databaseReference.addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                // Recorre cada nodo hijo en la referencia de "usuarios"
                for (DataSnapshot userSnapshot : snapshot.getChildren()) {
                    // Obtiene el valor del correo del nodo actual
                    String correo = userSnapshot.child("mail").getValue(String.class);
                    if (correo != null) {
                        // Si el correo no es nulo, agrega una fila a la tabla con el correo
                        agregarFilaCorreo(correo);
                    }
                }
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                // Muestra un mensaje de error si falla la carga de correos
                Toast.makeText(EliminarAdmin.this, "Error al cargar los correos: " + error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
    }

    // Método para agregar una fila con un correo en la tabla
    private void agregarFilaCorreo(String correo) {
        // Crea una nueva fila de tabla
        TableRow row = new TableRow(this);
        // Crea un nuevo TextView para mostrar el correo
        TextView correoTextView = new TextView(this);

        // Asigna el texto del correo al TextView y configura su estilo
        correoTextView.setText(correo);
        correoTextView.setPadding(16, 16, 16, 16);

        // Asigna un listener para seleccionar el correo al hacer clic en el TextView
        correoTextView.setOnClickListener(view -> et_correo.setText(correo));

        // Añade el TextView a la fila y la fila a la tabla
        row.addView(correoTextView);
        tbl_eliminar_administradores.addView(row);
    }

    // Método para eliminar un usuario por su correo en la base de datos
    private void eliminarUsuarioPorCorreo(String correo) {
        // Realiza una consulta en la base de datos buscando el usuario por el correo
        databaseReference.orderByChild("mail").equalTo(correo).addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                if (snapshot.exists()) {
                    // Recorre cada usuario encontrado con el correo
                    for (DataSnapshot userSnapshot : snapshot.getChildren()) {
                        // Elimina el usuario de la base de datos
                        userSnapshot.getRef().removeValue()
                                .addOnSuccessListener(aVoid -> {
                                    // Muestra un mensaje de éxito y limpia el campo de correo
                                    Toast.makeText(EliminarAdmin.this, "Usuario eliminado de la base de datos.", Toast.LENGTH_SHORT).show();
                                    et_correo.setText("");

                                    // Recarga la lista de correos en la tabla
                                    cargarCorreos();

                                    // Llama al método para eliminar del Auth de Firebase
                                    eliminarAuthPorCorreo(correo);
                                })
                                .addOnFailureListener(e -> {
                                    // Muestra un mensaje de error si la eliminación falla
                                    Toast.makeText(EliminarAdmin.this, "Error al eliminar el usuario: " + e.getMessage(), Toast.LENGTH_SHORT).show();
                                });
                    }
                } else {
                    // Muestra un mensaje si no se encontró el usuario
                    Toast.makeText(EliminarAdmin.this, "Usuario no encontrado.", Toast.LENGTH_SHORT).show();
                }
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                // Muestra un mensaje de error si la consulta es cancelada
                Toast.makeText(EliminarAdmin.this, "Error: " + error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
    }

    // Método para eliminar un usuario de Firebase Authentication usando una función en la nube
    private void eliminarAuthPorCorreo(String correo) {
        // Registra en el log el correo a eliminar
        Log.d("EliminarAdmin", "Correo a eliminar: " + correo);

        // Llama a la función en la nube "eliminarUsuarioPorCorreo" pasando el correo como parámetro
        FirebaseFunctions.getInstance()
                .getHttpsCallable("eliminarUsuarioPorCorreo")
                .call(Collections.singletonMap("correo", correo))
                .addOnSuccessListener(httpsCallableResult -> {
                    // Muestra un mensaje si la eliminación de Auth fue exitosa
                    Toast.makeText(EliminarAdmin.this, "Usuario eliminado de Firebase Auth.", Toast.LENGTH_SHORT).show();
                })
                .addOnFailureListener(e -> {
                    // Muestra un mensaje de error si la eliminación falla
                    Toast.makeText(EliminarAdmin.this, "Error al eliminar el usuario de Auth: " + e.getMessage(), Toast.LENGTH_SHORT).show();
                });
    }

}

#

## MainActivity

// Paquete de la actividad
package activities;

// Importación de clases necesarias para gestionar la navegación y la interfaz de usuario
import android.content.Intent;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;

// Importación de soporte para una interfaz más inmersiva en dispositivos modernos
import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;

// Importación de recursos propios del proyecto
import com.example.socialab2.R;

// Importación de interfaces de usuario para navegar a Login y Registro
import ui.Login;
import ui.Registro;

// Definición de la clase MainActivity que extiende AppCompatActivity para representar la pantalla principal
public class MainActivity extends AppCompatActivity {
    
    // Declaración de los botones para iniciar sesión y registrar un nuevo usuario
    private Button loginButton, registroButton;

    // Método onCreate que se ejecuta cuando la actividad es creada
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Activa el modo de "borde a borde" para aprovechar la pantalla completa
        EdgeToEdge.enable(this);

        // Asigna el layout XML que define la interfaz de la actividad principal
        setContentView(R.layout.activity_main);

        // Inicializa los botones desde el layout usando sus identificadores
        loginButton = findViewById(R.id.loginButton);
        registroButton = findViewById(R.id.registroButton);

        // Verifica si los botones fueron encontrados en el layout
        if (loginButton == null) {
            // Registra un mensaje de error si loginButton no fue encontrado
            Log.e("MainActivity", "loginButton is null");
        }
        if (registroButton == null) {
            // Registra un mensaje de error si registroButton no fue encontrado
            Log.e("MainActivity", "registroButton is null");
        }

        // Configura el listener para el botón de inicio de sesión
        loginButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Crea un Intent para navegar a la actividad de Login
                Intent intent = new Intent(MainActivity.this, Login.class);
                startActivity(intent); // Inicia la actividad de Login
            }
        });

        // Configura el listener para el botón de registro
        registroButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Crea un Intent para navegar a la actividad de Registro
                Intent intent = new Intent(MainActivity.this, Registro.class);
                startActivity(intent); // Inicia la actividad de Registro
            }
        });
    }
}

#

## MenuAdministrador

// Paquete de la actividad
package activities;

// Importación de clases necesarias para gestionar la navegación y la interfaz de usuario
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;

// Importación de soporte para la interfaz inmersiva y anotaciones de nullabilidad
import androidx.activity.EdgeToEdge;
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

// Importación de recursos propios del proyecto
import com.example.socialab2.R;

// Importación de interfaces de usuario para navegar a la pantalla de Registro
import ui.Registro;

// Definición de la clase MenuAdmin que extiende AppCompatActivity para representar el menú principal de administración
public class MenuAdmin extends AppCompatActivity {

    // Declaración de botones para diferentes acciones administrativas
    private Button btnCrear, btnEditar, btnEliminar, btnVerUsuarios;

    // Método onCreate que se ejecuta cuando la actividad es creada
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Asigna el layout XML que define la interfaz de la actividad de administración
        setContentView(R.layout.administrador);

        // Inicializa los botones desde el layout usando sus identificadores
        btnCrear = findViewById(R.id.btnCrear);
        btnEditar = findViewById(R.id.btnEditar);
        btnEliminar = findViewById(R.id.btnEliminar);
        btnVerUsuarios = findViewById(R.id.btnVerUsuarios);

        // Configura el listener para el botón de "Crear Usuario"
        btnCrear.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Crea un Intent para navegar a la actividad de CrearUsuarioAdmin
                Intent intent = new Intent(MenuAdmin.this, CrearUsuarioAdmin.class);
                startActivity(intent); // Inicia la actividad de Crear Usuario
            }
        });

        // Configura el listener para el botón de "Ver Usuarios"
        btnVerUsuarios.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Crea un Intent para navegar a la actividad de VerUsuarios
                Intent intent = new Intent(MenuAdmin.this, VerUsuarios.class);
                startActivity(intent); // Inicia la actividad de Ver Usuarios
            }
        });

        // Configura el listener para el botón de "Editar Usuario"
        btnEditar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Crea un Intent para navegar a la actividad de EditarAdmin
                Intent intent = new Intent(MenuAdmin.this, EditarAdmin.class);
                startActivity(intent); // Inicia la actividad de Editar Usuario
            }
        });

        // Configura el listener para el botón de "Eliminar Usuario"
        btnEliminar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Crea un Intent para navegar a la actividad de EliminarAdmin
                Intent intent = new Intent(MenuAdmin.this, EliminarAdmin.class);
                startActivity(intent); // Inicia la actividad de Eliminar Usuario
            }
        });
    }
}

#

## OlvideLaContraseña
// Paquete de la actividad
package activities;

// Importación de clases necesarias para la gestión de la interfaz de usuario
import android.os.Bundle;
import android.view.View;
import android.widget.Button;

// Importación de anotaciones de nullabilidad y soporte para actividades de la aplicación
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

// Importación de recursos propios del proyecto
import com.example.socialab2.R;

// Definición de la clase OlvidarPass que extiende AppCompatActivity para la funcionalidad de recuperación de contraseña
public class OlvidarPass extends AppCompatActivity {

    // Declaración de los botones: uno para regresar y otro para recuperar la contraseña
    private Button backButtonOlvidarPass, recuperarPassButton;

    // Método onCreate que se ejecuta cuando la actividad es creada
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Asigna el layout XML que define la interfaz de la actividad de recuperación de contraseña
        setContentView(R.layout.olvidarpass);

        // Inicializa los botones desde el layout usando sus identificadores
        backButtonOlvidarPass = findViewById(R.id.backButtonOlvidarPass);
        recuperarPassButton = findViewById(R.id.recuperarPassButton);

        // Configura el listener para el botón de "Volver"
        backButtonOlvidarPass.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // Cierra la actividad actual y regresa a la actividad previa
                finish();
            }
        });

        // Nota: recuperarPassButton está declarado pero no tiene funcionalidad configurada en este momento.
    }
}

#

## VerUsuarios

// Paquete de la actividad
package activities;

// Importación de clases necesarias para la interfaz y la manipulación de datos
import android.os.Bundle;
import android.text.Editable;
import android.text.TextWatcher;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TableLayout;
import android.widget.TableRow;
import android.widget.TextView;
import android.widget.Toast;

// Importación de anotaciones de nullabilidad y soporte para la interfaz de usuario
import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

// Importación de Firebase y recursos propios del proyecto
import com.example.socialab2.R;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;

import java.util.ArrayList;
import java.util.List;

// Importación del modelo de usuario
import models.User;

// Definición de la clase VerUsuarios que extiende AppCompatActivity para visualizar y buscar usuarios
public class VerUsuarios extends AppCompatActivity {

    // Declaración de los componentes de la interfaz y variables para la funcionalidad de usuarios
    private EditText editTextBuscar;
    private Button buttonVolver;
    private TableLayout tblUser;
    private DatabaseReference databaseReference;
    private List<User> userList = new ArrayList<>();

    // Método onCreate que se ejecuta cuando la actividad es creada
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Asigna el layout XML que define la interfaz de la actividad de visualización de usuarios
        setContentView(R.layout.verusuario);

        // Inicializa los componentes de la interfaz de usuario
        editTextBuscar = findViewById(R.id.editTextBuscar);
        buttonVolver = findViewById(R.id.buttonVolver);
        tblUser = findViewById(R.id.tblUser);

        // Inicializa la referencia a la base de datos en la ubicación "usuarios"
        databaseReference = FirebaseDatabase.getInstance().getReference("usuarios");

        // Cargar los usuarios desde la base de datos de Firebase
        cargarUsuarios();

        // Configurar la búsqueda reactiva en el campo de búsqueda
        editTextBuscar.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence s, int start, int count, int after) {
            }

            // Filtra los usuarios en tiempo real mientras se escribe en el campo de búsqueda
            @Override
            public void onTextChanged(CharSequence s, int start, int before, int count) {
                String searchEmail = s.toString();
                if (searchEmail.isEmpty()) {
                    mostrarUsuarios(userList);  // Muestra todos los usuarios si el campo de búsqueda está vacío
                } else {
                    filtrarUsuariosPorCorreo(searchEmail);  // Filtra los usuarios por correo en tiempo real
                }
            }

            @Override
            public void afterTextChanged(Editable s) {
            }
        });

        // Configurar el botón de "Volver"
        buttonVolver.setOnClickListener(view -> finish());
    }

    // Método para cargar los usuarios desde Firebase
    private void cargarUsuarios() {
        // Limpiar la tabla antes de cargar los usuarios
        tblUser.removeAllViews();

        // Escucha los datos de Firebase una única vez
        databaseReference.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                // Limpiar la lista de usuarios
                userList.clear();
                // Iterar sobre los datos recibidos
                for (DataSnapshot userSnapshot : snapshot.getChildren()) {
                    // Obtener el usuario de cada DataSnapshot y añadirlo a la lista
                    User user = userSnapshot.getValue(User.class);
                    if (user != null) {
                        userList.add(user);
                    }
                }
                mostrarUsuarios(userList);  // Muestra todos los usuarios después de cargar
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                // Muestra un mensaje de error en caso de falla al cargar los usuarios
                Toast.makeText(VerUsuarios.this, "Error al cargar usuarios: " + error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
    }

    // Método para mostrar usuarios en la tabla
    private void mostrarUsuarios(List<User> usuarios) {
        // Limpiar la tabla antes de mostrar los datos
        tblUser.removeAllViews();

        // Crear y agregar la fila de encabezado
        TableRow headerRow = new TableRow(this);
        headerRow.addView(createTextView("Correo"));
        tblUser.addView(headerRow);

        // Llenar la tabla solo con los correos de los usuarios
        for (User user : usuarios) {
            TableRow row = new TableRow(this);
            row.addView(createTextView(user.getMail()));
            tblUser.addView(row);
        }
    }

    // Método para crear un TextView con estilo y texto dado
    private TextView createTextView(String text) {
        TextView textView = new TextView(this);
        textView.setText(text);
        textView.setPadding(16, 16, 16, 16);  // Establece un margen alrededor del texto
        return textView;
    }

    // Método para filtrar los usuarios por correo
    private void filtrarUsuariosPorCorreo(String correo) {
        // Crear una lista filtrada de usuarios
        List<User> filteredList = new ArrayList<>();
        for (User user : userList) {
            if (user.getMail().toLowerCase().contains(correo.toLowerCase())) {
                filteredList.add(user);  // Añadir a la lista si el correo coincide parcialmente
            }
        }
        mostrarUsuarios(filteredList);  // Muestra los usuarios filtrados en la tabla
    }
}

#

## Carpeta Models Jobs
 
// Paquete que contiene el modelo de datos
package models;

// Clase Jobs que representa los datos de una oferta de trabajo
public class Jobs {
    // Atributos privados de la clase para almacenar la información de la oferta de trabajo
    private String id;             // ID único de la oferta
    private String title;          // Título del trabajo
    private String description;    // Descripción de la oferta
    private String salary;         // Salario ofrecido
    private String vacancies;      // Número de vacantes
    private String mode;           // Modalidad de trabajo (por ejemplo, remoto, presencial)
    private String deadline;       // Fecha límite para aplicar
    private String companyName;    // Nombre de la compañía que ofrece el trabajo
    private String mail;           // Correo de contacto para la oferta

    // Constructor vacío requerido para ciertas operaciones como deserialización
    public Jobs() {
    }

    // Constructor completo para inicializar todos los atributos
    public Jobs(String id, String title, String description, String salary, String vacancies, String mode, String deadline, String companyName, String mail) {
        this.id = id;
        this.title = title;
        this.description = description;
        this.salary = salary;
        this.vacancies = vacancies;
        this.mode = mode;
        this.deadline = deadline;
        this.companyName = companyName;
        this.mail = mail;
    }

    // Métodos getter y setter para cada atributo

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getSalary() {
        return salary;
    }

    public void setSalary(String salary) {
        this.salary = salary;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public String getVacancies() {
        return vacancies;
    }

    public void setVacancies(String vacancies) {
        this.vacancies = vacancies;
    }

    public String getMode() {
        return mode;
    }

    public void setMode(String mode) {
        this.mode = mode;
    }

    public String getDeadline() {
        return deadline;
    }

    public void setDeadline(String deadline) {
        this.deadline = deadline;
    }

    public String getCompanyName() {
        return companyName;
    }

    public void setCompanyName(String companyName) {
        this.companyName = companyName;
    }

    public String getMail() {
        return mail;
    }

    public void setMail(String mail) {
        this.mail = mail;
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    // Método toString para convertir el objeto a una representación en forma de cadena
    @Override
    public String toString() {
        return "Jobs{" +
                "id='" + id + '\'' +
                ", title='" + title + '\'' +
                ", description='" + description + '\'' +
                ", salary='" + salary + '\'' +
                ", vacancies='" + vacancies + '\'' +
                ", mode='" + mode + '\'' +
                ", deadline='" + deadline + '\'' +
                ", companyName='" + companyName + '\'' +
                ", mail='" + mail + '\'' +
                '}';
    }
}

#

## Carpeta Models Users

// Paquete que contiene el modelo de datos
package models;

// Clase User que representa los datos de un usuario
public class User {
    // Atributos privados de la clase para almacenar la información del usuario
    private String name;            // Nombre del usuario
    private String lastName;        // Apellido del usuario
    private String rut;             // Número de identificación (RUT)
    private String nHome;           // Número de casa
    private String commune;         // Comuna
    private String region;          // Región
    private String phone;           // Teléfono
    private String mail;            // Correo electrónico
    private String street;          // Calle
    private String user_Type;       // Tipo de usuario (por ejemplo, admin o regular)
    private String specialization;  // Especialización del usuario

    // Constructor vacío, útil para ciertos procesos de deserialización y frameworks
    public User() {
    }

    // Constructor completo para inicializar todos los atributos
    public User(String name, String lastName, String rut, String nHome, String commune, String region, String phone, String mail, String user_Type, String specialization, String street) {
        this.name = name;
        this.lastName = lastName;
        this.rut = rut;
        this.nHome = nHome;
        this.commune = commune;
        this.region = region;
        this.phone = phone;
        this.mail = mail;
        this.user_Type = user_Type;
        this.specialization = specialization;
        this.street = street;
    }

    // Métodos getter y setter para cada atributo

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getRut() {
        return rut;
    }

    public void setRut(String rut) {
        this.rut = rut;
    }

    public String getnHome() {
        return nHome;
    }

    public void setnHome(String nHome) {
        this.nHome = nHome;
    }

    public String getCommune() {
        return commune;
    }

    public void setCommune(String commune) {
        this.commune = commune;
    }

    public String getRegion() {
        return region;
    }

    public void setRegion(String region) {
        this.region = region;
    }

    public String getPhone() {
        return phone;
    }

    public void setPhone(String phone) {
        this.phone = phone;
    }

    public String getMail() {
        return mail;
    }

    public void setMail(String mail) {
        this.mail = mail;
    }

    public String getUserType() {
        return user_Type;
    }

    public void setUserType(String user_Type) {
        this.user_Type = user_Type;
    }

    public String getSpecialization() {
        return specialization;
    }

    public void setSpecialization(String specialization) {
        this.specialization = specialization;
    }

    public String getStreet() {
        return street;
    }

    public void setStreet(String street) {
        this.street = street;
    }

    // Método toString para convertir el objeto en una representación de texto, útil para depuración
    @Override
    public String toString() {
        return "User{" +
                "name='" + name + '\'' +
                ", lastName='" + lastName + '\'' +
                ", rut='" + rut + '\'' +
                ", nHome='" + nHome + '\'' +
                ", commune='" + commune + '\'' +
                ", region='" + region + '\'' +
                ", phone='" + phone + '\'' +
                ", mail='" + mail + '\'' +
                ", street='" + street + '\'' +
                ", user_Type='" + user_Type + '\'' +
                ", specialization='" + specialization + '\'' +
                '}';
    }
}

#

## Carpeta UI Login.

// Paquete de la interfaz de usuario
package ui;

import android.content.Intent;
import android.os.Bundle;
import android.util.Log;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

import com.example.socialab2.R;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;

import activities.MainActivity;
import activities.MenuAdmin;
import activities.OlvidarPass;

public class Login extends AppCompatActivity {
    private FirebaseAuth mAuth;            // Autenticación de Firebase
    private Button loginButton, backButton;
    private TextView forgotPasswordTextView;
    private EditText emailLogin, passwordEditText;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.login);

        // Inicializar FirebaseAuth
        mAuth = FirebaseAuth.getInstance();

        // Asociar elementos de la interfaz con sus vistas
        emailLogin = findViewById(R.id.emailLogin);
        passwordEditText = findViewById(R.id.passwordEditText);
        loginButton = findViewById(R.id.loginButton);
        backButton = findViewById(R.id.backButton);
        forgotPasswordTextView = findViewById(R.id.forgotPasswordTextView);

        // Configurar botón para volver a la pantalla principal
        backButton.setOnClickListener(view -> {
            Intent intent = new Intent(Login.this, MainActivity.class);
            startActivity(intent);
        });

        // Configurar enlace para recuperación de contraseña
        forgotPasswordTextView.setOnClickListener(view -> {
            Intent intent = new Intent(Login.this, OlvidarPass.class);
            startActivity(intent);
        });

        // Configurar botón para iniciar sesión
        loginButton.setOnClickListener(view -> {
            String email = emailLogin.getText().toString();
            String password = passwordEditText.getText().toString();
            signIn(email, password);
        });
    }

    // Método para iniciar sesión
    private void signIn(String email, String password) {
        // Validar el correo y la contraseña antes de intentar iniciar sesión
        if (email.isEmpty() || !email.endsWith("@gmail.com")) {
            Toast.makeText(Login.this, "Por favor, ingrese un correo de Gmail válido", Toast.LENGTH_SHORT).show();
            return;
        }
        if (password.isEmpty() || password.length() < 6) {
            Toast.makeText(Login.this, "Por favor, ingrese una contraseña válida de al menos 6 caracteres", Toast.LENGTH_SHORT).show();
            return;
        }

        // Autenticación con Firebase
        mAuth.signInWithEmailAndPassword(email, password)
                .addOnCompleteListener(this, task -> {
                    if (task.isSuccessful()) {
                        Log.d("AUTH", "signInWithEmail:success");
                        FirebaseUser user = mAuth.getCurrentUser();
                        if (user != null) {
                            String userId = user.getUid();
                            DatabaseReference databaseReference = FirebaseDatabase.getInstance().getReference("usuarios").child(userId);

                            // Obtener el tipo de usuario de la base de datos y redirigir según el tipo
                            databaseReference.addListenerForSingleValueEvent(new ValueEventListener() {
                                @Override
                                public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                    if (dataSnapshot.exists()) {
                                        String tipoUsuario = dataSnapshot.child("userType").getValue(String.class);
                                        Intent intent;

                                        if (tipoUsuario != null) {
                                            switch (tipoUsuario) {
                                                case "admin":
                                                    Toast.makeText(Login.this, "Bienvenido Admin", Toast.LENGTH_SHORT).show();
                                                    intent = new Intent(Login.this, MenuAdmin.class);
                                                    break;
                                                case "Empresa":
                                                    Toast.makeText(Login.this, "Bienvenido Empresa", Toast.LENGTH_SHORT).show();
                                                    intent = new Intent(Login.this, PerfilEmpresa.class);
                                                    break;
                                                default:
                                                    Toast.makeText(Login.this, "Bienvenido Usuario", Toast.LENGTH_SHORT).show();
                                                    intent = new Intent(Login.this, Perfilusuario.class);
                                                    break;
                                            }

                                            intent.putExtra("userId", userId); // Pasar el userId a la actividad de destino
                                            startActivity(intent);
                                            finish();
                                        } else {
                                            Toast.makeText(Login.this, "Error al obtener los datos del usuario", Toast.LENGTH_SHORT).show();
                                        }
                                    } else {
                                        Toast.makeText(Login.this, "Error al obtener los datos del usuario", Toast.LENGTH_SHORT).show();
                                    }
                                }

                                @Override
                                public void onCancelled(@NonNull DatabaseError databaseError) {
                                    Log.e("DB_ERROR", "Error al obtener datos del usuario", databaseError.toException());
                                }
                            });
                        }
                    } else {
                        Log.w("AUTH", "signInWithEmail:failure", task.getException());
                        Toast.makeText(Login.this, "Credenciales Incorrectas", Toast.LENGTH_SHORT).show();
                        updateUI(null); // Actualizar interfaz en caso de fallo
                    }
                });
    }

    // Método para actualizar la interfaz de usuario
    private void updateUI(FirebaseUser user) {
        if (user != null) {
            Intent intent = new Intent(Login.this, Perfilusuario.class);
            startActivity(intent);
        } else {
            Toast.makeText(Login.this, "Inicio de sesión fallido. Por favor, inténtalo de nuevo.", Toast.LENGTH_SHORT).show();
        }
    }
}

#

## Carpeta UI PerfilEmpresa

// Paquete de la interfaz de usuario
package ui;

import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.LinearLayout;
import android.widget.TextView;
import android.widget.Toast;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;

import com.example.socialab2.R;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseException;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;

import models.Jobs;

public class PerfilEmpresa extends AppCompatActivity {

    private LinearLayout linearLayoutJobs;            // Contenedor para las tarjetas de empleos
    private DatabaseReference jobsDatabase;           // Referencia a la base de datos de empleos en Firebase
    private FirebaseAuth mAuth;                       // Instancia de autenticación Firebase
    private FirebaseUser currentUser;                 // Usuario autenticado actualmente

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.perfilempresa);

        // Inicializar Firebase Auth y Database
        mAuth = FirebaseAuth.getInstance();
        currentUser = mAuth.getCurrentUser();
        jobsDatabase = FirebaseDatabase.getInstance().getReference("jobs");

        // Inicializar LinearLayout para mostrar las tarjetas de empleos
        linearLayoutJobs = findViewById(R.id.linearLayoutJobs);

        // Configurar el botón de crear empleo
        Button btnCreateJob = findViewById(R.id.btnCreateJob);
        btnCreateJob.setOnClickListener(v -> showAddEditJobDialog(null, false));

        // Cargar y mostrar los empleos desde Firebase
        loadJobsFromFirebase();
    }

    // Método para cargar empleos desde Firebase y mostrarlos en la interfaz
    private void loadJobsFromFirebase() {
        jobsDatabase.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                linearLayoutJobs.removeAllViews(); // Limpiar las vistas previas

                for (DataSnapshot jobSnapshot : snapshot.getChildren()) {
                    try {
                        Jobs job = jobSnapshot.getValue(Jobs.class);
                        if (job != null) {
                            addJobCard(job); // Agregar cada empleo como una tarjeta
                        }
                    } catch (DatabaseException e) {
                        Toast.makeText(PerfilEmpresa.this, "Error al convertir datos de Firebase", Toast.LENGTH_SHORT).show();
                        e.printStackTrace();
                    }
                }
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                Toast.makeText(PerfilEmpresa.this, "Error al cargar empleos", Toast.LENGTH_SHORT).show();
            }
        });
    }

    // Método para crear y añadir una tarjeta de empleo al LinearLayout
    private void addJobCard(Jobs job) {
        // Inflar el diseño de la tarjeta de empleo
        View jobCard = getLayoutInflater().inflate(R.layout.job_card, null);

        // Obtener referencias a los elementos de la tarjeta
        TextView tvJobTitle = jobCard.findViewById(R.id.tvJobTitle);
        TextView tvJobDescription = jobCard.findViewById(R.id.tvJobDescription);
        TextView tvJobSalary = jobCard.findViewById(R.id.tvJobSalary);
        TextView tvJobVacancies = jobCard.findViewById(R.id.tvJobVacancies);
        TextView tvJobMode = jobCard.findViewById(R.id.tvJobMode);
        TextView tvJobDeadline = jobCard.findViewById(R.id.tvJobDeadline);
        Button btnEdit = jobCard.findViewById(R.id.btn_edit);
        Button btnDelete = jobCard.findViewById(R.id.btn_delete);

        // Asignar datos a los elementos de la tarjeta
        tvJobTitle.setText(job.getTitle());
        tvJobDescription.setText(job.getDescription());
        tvJobSalary.setText("Sueldo: " + job.getSalary());
        tvJobVacancies.setText("Vacantes: " + job.getVacancies());
        tvJobMode.setText("Modalidad: " + job.getMode());
        tvJobDeadline.setText("Fecha límite: " + job.getDeadline());

        // Configurar botones de editar y eliminar
        btnEdit.setOnClickListener(v -> showAddEditJobDialog(job, true));
        btnDelete.setOnClickListener(v -> deleteJobFromFirebase(job.getId()));

        // Añadir la tarjeta al LinearLayout
        linearLayoutJobs.addView(jobCard);
    }

    // Método para mostrar el diálogo de agregar/editar empleo
    private void showAddEditJobDialog(Jobs job, boolean isEditing) {
        AlertDialog.Builder dialogBuilder = new AlertDialog.Builder(this);
        LayoutInflater inflater = getLayoutInflater();
        View dialogView = inflater.inflate(R.layout.dialog_add_edit_job, null);
        dialogBuilder.setView(dialogView);

        // Obtener referencias a los campos de entrada en el diálogo
        EditText etJobTitle = dialogView.findViewById(R.id.etJobTitle);
        EditText etJobDescription = dialogView.findViewById(R.id.etJobDescription);
        EditText etJobSalary = dialogView.findViewById(R.id.etJobSalary);
        EditText etJobVacancies = dialogView.findViewById(R.id.etJobVacancies);
        EditText etJobMode = dialogView.findViewById(R.id.etJobMode);
        EditText etJobDeadline = dialogView.findViewById(R.id.etJobDeadline);
        EditText etCompanyName = dialogView.findViewById(R.id.etCompanyName);
        EditText etCompanyEmail = dialogView.findViewById(R.id.etCompanyEmail);

        // Configurar campos si estamos editando un empleo existente
        if (isEditing && job != null) {
            etJobTitle.setText(job.getTitle());
            etJobDescription.setText(job.getDescription());
            etJobSalary.setText(job.getSalary());
            etJobVacancies.setText(job.getVacancies());
            etJobMode.setText(job.getMode());
            etJobDeadline.setText(job.getDeadline());
            etCompanyName.setText(job.getCompanyName());
            etCompanyEmail.setText(job.getMail());
        }

        // Configuración del botón positivo en el diálogo
        dialogBuilder.setPositiveButton(isEditing ? "Actualizar" : "Agregar", (dialog, which) -> {
            // Obtener los valores de los campos de entrada
            String title = etJobTitle.getText().toString().trim();
            String description = etJobDescription.getText().toString().trim();
            String salary = etJobSalary.getText().toString().trim();
            String vacancies = etJobVacancies.getText().toString().trim();
            String mode = etJobMode.getText().toString().trim();
            String deadline = etJobDeadline.getText().toString().trim();
            String companyName = etCompanyName.getText().toString().trim();
            String mail = etCompanyEmail.getText().toString().trim();

            if (isEditing && job != null) {
                // Actualizar un empleo existente
                updateJobInFirebase(new Jobs(job.getId(), title, description, salary, vacancies, mode, deadline, companyName, mail));
            } else {
                // Agregar un nuevo empleo
                addJobToFirebase(new Jobs(null, title, description, salary, vacancies, mode, deadline, companyName, mail));
            }
        });

        dialogBuilder.setNegativeButton("Cancelar", (dialog, which) -> dialog.dismiss());
        AlertDialog dialog = dialogBuilder.create();
        dialog.show();
    }

    // Métodos para agregar, actualizar y eliminar empleos en Firebase
    private void addJobToFirebase(Jobs job) {
        // Generar un nuevo ID y guardar el empleo en Firebase
        String jobId = jobsDatabase.push().getKey();
        job.setId(jobId);
        jobsDatabase.child(jobId).setValue(job).addOnCompleteListener(task -> {
            if (task.isSuccessful()) {
                Toast.makeText(PerfilEmpresa.this, "Empleo agregado", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(PerfilEmpresa.this, "Error al agregar empleo", Toast.LENGTH_SHORT).show();
            }
        });
    }

    private void updateJobInFirebase(Jobs job) {
        // Actualizar el empleo existente en Firebase
        jobsDatabase.child(job.getId()).setValue(job).addOnCompleteListener(task -> {
            if (task.isSuccessful()) {
                Toast.makeText(PerfilEmpresa.this, "Empleo actualizado", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(PerfilEmpresa.this, "Error al actualizar empleo", Toast.LENGTH_SHORT).show();
            }
        });
    }

    private void deleteJobFromFirebase(String jobId) {
        // Eliminar el empleo de Firebase
        jobsDatabase.child(jobId).removeValue().addOnCompleteListener(task -> {
            if (task.isSuccessful()) {
                Toast.makeText(PerfilEmpresa.this, "Empleo eliminado", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(PerfilEmpresa.this, "Error al eliminar empleo", Toast.LENGTH_SHORT).show();
            }
        });
    }
}

#

## Carpeta UI PerfilUsuario

package ui;

// Importaciones necesarias para el funcionamiento de la actividad
import android.content.Intent;
import android.os.Bundle;
import android.text.TextUtils;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ImageView;
import android.widget.Toast;

import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

import com.example.socialab2.R;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;

import java.util.HashMap;
import java.util.Map;

import models.User;

public class Perfilusuario extends AppCompatActivity {

    // Declaración de variables para elementos de UI y Firebase
    private Button btn_edit, btn_delete, btn_logout;
    private EditText et_nombre, et_apellido, et_Rut, et_calle, et_numeroCasa, et_comuna, et_region, et_telefono, et_email, Espelizacion;
    private DatabaseReference databaseReference;
    private ImageView profileImage;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.perfilusuario);

        // Inicializa los elementos de UI
        profileImage = findViewById(R.id.profileImage);
        btn_edit = findViewById(R.id.btn_edit);
        btn_delete = findViewById(R.id.btn_delete);
        btn_logout = findViewById(R.id.btn_logout);
        et_nombre = findViewById(R.id.et_nombre);
        et_apellido = findViewById(R.id.et_apellido);
        et_Rut = findViewById(R.id.et_Rut);
        et_calle = findViewById(R.id.et_calle);
        et_numeroCasa = findViewById(R.id.et_numeroCasa);
        et_comuna = findViewById(R.id.et_comuna);
        et_region = findViewById(R.id.et_region);
        et_telefono = findViewById(R.id.et_telefono);
        et_email = findViewById(R.id.et_email);
        Espelizacion = findViewById(R.id.Especialización);

        // Obtiene el ID del usuario de la intención
        String userId = getIntent().getStringExtra("userId");
        databaseReference = FirebaseDatabase.getInstance().getReference("usuarios");

        // Carga datos del usuario si el ID es válido
        if (userId != null) {
            FirebaseUser user = FirebaseAuth.getInstance().getCurrentUser();
            cargarDatosUsuario(user);
        }

        // Configura los listeners para botones de editar, eliminar y cerrar sesión
        btn_edit.setOnClickListener(view -> actualizarPerfil());
        btn_delete.setOnClickListener(view -> eliminarPerfil());
        btn_logout.setOnClickListener(view -> {
            Intent intent = new Intent(Perfilusuario.this, Login.class);
            startActivity(intent);
            finish();
        });
    }

    // Carga los datos del usuario desde Firebase y los muestra en la UI
    private void cargarDatosUsuario(FirebaseUser user) {
        if (user == null) {
            Toast.makeText(Perfilusuario.this, "Usuario no autenticado", Toast.LENGTH_SHORT).show();
            return;
        }

        String id = user.getUid();
        databaseReference.child(id).addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(DataSnapshot dataSnapshot) {
                if (dataSnapshot.exists()) {
                    User usuario = dataSnapshot.getValue(User.class);
                    if (usuario != null) {
                        // Muestra los datos del usuario en los campos correspondientes
                        et_nombre.setText(usuario.getName());
                        et_apellido.setText(usuario.getLastName());
                        et_Rut.setText(usuario.getRut());
                        et_calle.setText(usuario.getStreet());
                        et_numeroCasa.setText(usuario.getnHome());
                        et_comuna.setText(usuario.getCommune());
                        et_region.setText(usuario.getRegion());
                        et_telefono.setText(usuario.getPhone());
                        et_email.setText(usuario.getMail());
                        Espelizacion.setText(usuario.getSpecialization());
                    }
                } else {
                    Toast.makeText(Perfilusuario.this, "No se encontraron datos del usuario", Toast.LENGTH_SHORT).show();
                }
            }

            @Override
            public void onCancelled(DatabaseError databaseError) {
                Toast.makeText(Perfilusuario.this, "Error al cargar los datos: " + databaseError.getMessage(), Toast.LENGTH_SHORT).show();
                Log.e("FirebaseError", "Error al cargar datos: ", databaseError.toException());
            }
        });
    }

    // Actualiza el perfil del usuario en Firebase
    private void actualizarPerfil() {
        // Obtiene los datos ingresados por el usuario en la UI
        String nombre = et_nombre.getText().toString();
        String apellido = et_apellido.getText().toString();
        String rut = et_Rut.getText().toString();
        String direccion = et_calle.getText().toString();
        String numeroCasa = et_numeroCasa.getText().toString();
        String comuna = et_comuna.getText().toString();
        String region = et_region.getText().toString();
        String telefono = et_telefono.getText().toString();
        String correo = et_email.getText().toString();
        String specilization = Espelizacion.getText().toString();

        // Verifica si algún campo está vacío
        if (TextUtils.isEmpty(nombre) || TextUtils.isEmpty(apellido) || TextUtils.isEmpty(rut) || TextUtils.isEmpty(direccion)
                || TextUtils.isEmpty(numeroCasa) || TextUtils.isEmpty(comuna) || TextUtils.isEmpty(region)
                || TextUtils.isEmpty(telefono) || TextUtils.isEmpty(correo) || TextUtils.isEmpty(specilization)) {
            Toast.makeText(Perfilusuario.this, "Por favor, complete todos los campos", Toast.LENGTH_SHORT).show();
            return;
        }

        // Valida el RUT
        if (!validarRut(rut)) {
            Toast.makeText(Perfilusuario.this, "RUT inválido", Toast.LENGTH_SHORT).show();
            return;
        }

        FirebaseUser user = FirebaseAuth.getInstance().getCurrentUser();
        if (user != null) {
            String userId = user.getUid();
            DatabaseReference databaseReference = FirebaseDatabase.getInstance().getReference("usuarios").child(userId);

            // Crea un mapa con los datos actualizados
            Map<String, Object> actualizaciones = new HashMap<>();
            actualizaciones.put("name", nombre);
            actualizaciones.put("lastName", apellido);
            actualizaciones.put("rut", rut);
            actualizaciones.put("street", direccion);
            actualizaciones.put("nHome", numeroCasa);
            actualizaciones.put("commune", comuna);
            actualizaciones.put("region", region);
            actualizaciones.put("phone", telefono);
            actualizaciones.put("mail", correo);
            actualizaciones.put("specialization", specilization);

            // Actualiza los datos en Firebase
            databaseReference.updateChildren(actualizaciones)
                    .addOnSuccessListener(aVoid -> Toast.makeText(Perfilusuario.this, "Perfil actualizado", Toast.LENGTH_SHORT).show())
                    .addOnFailureListener(e -> Toast.makeText(Perfilusuario.this, "Error al actualizar el perfil", Toast.LENGTH_SHORT).show());
        } else {
            Toast.makeText(Perfilusuario.this, "Error: Usuario no autenticado", Toast.LENGTH_SHORT).show();
        }
    }

    // Valida el RUT usando el algoritmo de dígito verificador chileno
    private boolean validarRut(String rut) {
        rut = rut.replace(".", "").replace("-", "");
        if (rut.length() < 2) {
            return false;
        }

        String rutCuerpo = rut.substring(0, rut.length() - 1);
        char dv = rut.charAt(rut.length() - 1);

        int rutNumero;
        try {
            rutNumero = Integer.parseInt(rutCuerpo);
        } catch (NumberFormatException e) {
            return false;
        }

        int m = 0, s = 1;
        while (rutNumero != 0) {
            s = (s + rutNumero % 10 * (9 - m++ % 6)) % 11;
            rutNumero /= 10;
        }

        char dvCalculado = (s > 0) ? (char) (s + 47) : 'K';
        return dvCalculado == dv;
    }

    // Elimina el perfil del usuario tanto de Firebase como de la autenticación
    private void eliminarPerfil() {
        FirebaseUser user = FirebaseAuth.getInstance().getCurrentUser();

        if (user != null) {
            String userId = user.getUid();
            DatabaseReference databaseReference = FirebaseDatabase.getInstance().getReference("usuarios");

            // Elimina el perfil de Firebase y luego la autenticación
            databaseReference.child(userId).removeValue()
                    .addOnSuccessListener(aVoid -> {
                        user.delete().addOnCompleteListener(task -> {
                            if (task.isSuccessful()) {
                                Toast.makeText(Perfilusuario.this, "Perfil y autenticación eliminados", Toast.LENGTH_SHORT).show();
                                Intent intent = new Intent(Perfilusuario.this, Login.class);
                                startActivity(intent);
                                finish();
                            } else {
                                Toast.makeText(Perfilusuario.this, "Error al eliminar la autenticación", Toast.LENGTH_SHORT).show();
                            }
                        });
                    })
                    .addOnFailureListener(e -> Toast.makeText(Perfilusuario.this, "Error al eliminar el perfil", Toast.LENGTH_SHORT).show());
        } else {
            Toast.makeText(Perfilusuario.this, "Error: Usuario no autenticado", Toast.LENGTH_SHORT).show();
        }
    }
}

#

## Carpeta UI Registro

package ui;

import android.content.Intent;
import android.os.Bundle;
import android.text.TextUtils;
import android.util.Log;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.Toast;

import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

import com.example.socialab2.R;
import com.google.firebase.FirebaseApp;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;

import activities.MainActivity;
import models.User;

public class Registro extends AppCompatActivity {

    // Declaración de variables para Firebase Authentication y Firebase Database
    private FirebaseAuth mAuth;
    private DatabaseReference databaseReference;

    // Declaración de elementos de la interfaz gráfica
    private EditText emailRegister, passwordRegister, confirmPasswordRegister;
    private Button buttonRegister, backButtonRegister;
    private RadioGroup rgGrupoTipo;
    private RadioButton rbEntrenador, rbAdministrador, rbUsuario, rbEmpresa;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.registro);

        // Inicializa Firebase Database y obtiene la referencia a la base de datos "users"
        FirebaseDatabase database = FirebaseDatabase.getInstance();
        databaseReference = database.getReference("users");

        // Inicializa Firebase Auth
        mAuth = FirebaseAuth.getInstance();
        FirebaseApp.initializeApp(this);

        // Asigna los elementos de la vista a las variables
        rgGrupoTipo = findViewById(R.id.rgGrupoTipo);
        rbEntrenador = findViewById(R.id.rb_entrenador);
        rbAdministrador = findViewById(R.id.rb_administrador);
        rbUsuario = findViewById(R.id.rb_usuario);
        rbEmpresa = findViewById(R.id.rb_empresa);
        emailRegister = findViewById(R.id.emailRegister);
        passwordRegister = findViewById(R.id.passwordRegister);
        confirmPasswordRegister = findViewById(R.id.confirmPasswordRegister);
        buttonRegister = findViewById(R.id.buttonRegister);
        backButtonRegister = findViewById(R.id.backButtonRegister);

        // Configuración del botón "backButtonRegister" para regresar a la actividad principal (MainActivity)
        backButtonRegister.setOnClickListener(view -> {
            Intent intent = new Intent(Registro.this, MainActivity.class);
            startActivity(intent);
        });

        // Configuración del botón "buttonRegister" para registrar al usuario
        buttonRegister.setOnClickListener(view -> {
            // Obtiene los valores de los campos de texto
            String email = emailRegister.getText().toString().trim();
            String password = passwordRegister.getText().toString().trim();
            String confirmPassword = confirmPasswordRegister.getText().toString().trim();

            // Obtiene el tipo de usuario seleccionado usando el método obtenerTipoUsuario
            String tipoUsuario = obtenerTipoUsuario();

            // Llama al método guardarUsuario para validar y guardar el usuario en Firebase
            guardarUsuario(email, password, confirmPassword, tipoUsuario);
        });
    }

    // Método para obtener el tipo de usuario seleccionado en el RadioGroup
    private String obtenerTipoUsuario() {
        int selectedId = rgGrupoTipo.getCheckedRadioButtonId();
        if (selectedId == rbAdministrador.getId()) {
            return "Administrador";
        } else if (selectedId == rbUsuario.getId()) {
            return "Usuario";
        } else if (selectedId == rbEmpresa.getId()) {
            return "Empresa";
        } else if (selectedId == rbEntrenador.getId()) {
            return "Entrenador";
        }
        return "General";  // Valor predeterminado si no se selecciona nada
    }

    // Método para validar los campos de entrada y guardar el usuario
    private void guardarUsuario(String email, String password, String confirmPassword, String tipoUsuario) {

        // Verifica que todos los campos estén completos
        if (TextUtils.isEmpty(email) || TextUtils.isEmpty(password) || TextUtils.isEmpty(confirmPassword)) {
            Toast.makeText(Registro.this, "Por favor, complete todos los campos", Toast.LENGTH_SHORT).show();
            return;
        }

        // Valida que el correo sea de Gmail
        if (!email.endsWith("@gmail.com")) {
            Toast.makeText(Registro.this, "Ingrese un correo Gmail válido", Toast.LENGTH_SHORT).show();
            return;
        }

        // Verifica que las contraseñas coincidan y tengan al menos 6 caracteres
        if (password.length() < 6 || !password.equals(confirmPassword)) {
            Toast.makeText(Registro.this, "Las contraseñas no coinciden o son menores a 6 caracteres", Toast.LENGTH_SHORT).show();
            return;
        }

        // Llama al método registerUser para registrar al usuario en Firebase Authentication
        registerUser(email, password, tipoUsuario);
    }

    // Método para registrar el usuario en Firebase Authentication
    private void registerUser(String email, String password, String tipoUsuario) {
        mAuth.createUserWithEmailAndPassword(email, password)
                .addOnCompleteListener(this, task -> {
                    if (task.isSuccessful()) {
                        // Si el registro es exitoso, obtiene el usuario actual y guarda datos adicionales
                        FirebaseUser user = mAuth.getCurrentUser();
                        guardarDatosAdicionales(user, email, tipoUsuario);
                    } else {
                        // Muestra un mensaje de error si el registro falla
                        Toast.makeText(Registro.this, "Error en el registro: " + task.getException().getMessage(), Toast.LENGTH_SHORT).show();
                    }
                });
    }

    // Método para guardar datos adicionales en Firebase Database
    private void guardarDatosAdicionales(FirebaseUser user, String email, String tipoUsuario) {
        if (user == null) {
            Toast.makeText(Registro.this, "Usuario no autenticado", Toast.LENGTH_SHORT).show();
            return;
        }

        // Obtiene el ID del usuario
        String id = user.getUid();

        // Crea un objeto User con la información básica
        User usuario = new User("", "", "", "", "", "", "", email, tipoUsuario, "N/A", "");

        // Define la referencia de la base de datos y guarda el objeto User usando el UID del usuario
        DatabaseReference databaseReference = FirebaseDatabase.getInstance().getReference("usuarios");

        databaseReference.child(id).setValue(usuario)
                .addOnSuccessListener(aVoid -> {
                    // Muestra un mensaje de éxito y redirige a la pantalla de inicio de sesión (Login)
                    Toast.makeText(Registro.this, "Registro exitoso", Toast.LENGTH_SHORT).show();
                    Intent intent = new Intent(Registro.this, Login.class);
                    startActivity(intent);
                })
                .addOnFailureListener(e -> {
                    // Muestra un mensaje de error si falla el guardado
                    Toast.makeText(Registro.this, "Error al guardar los datos: " + e.getMessage(), Toast.LENGTH_SHORT).show();
                    Log.e("FirebaseError", "Error al guardar datos: ", e);
                });
    }
}

#

Final back-end

#
*Front-end
## iniciar sesion y registro

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"       <!-- Ancho del layout que ocupará toda la pantalla -->
    android:layout_height="match_parent"      <!-- Altura del layout que ocupará toda la pantalla -->
    android:orientation="vertical"            <!-- Orientación de los elementos en vertical -->
    android:background="@drawable/fondo1"     <!-- Fondo del layout con una imagen o color especificado en fondo1 -->
    android:padding="16dp">                   <!-- Espacio alrededor de los elementos dentro del layout -->

    <!-- Título (Logo) -->
    <com.google.android.material.textview.MaterialTextView
        android:layout_width="wrap_content"        <!-- Ancho del logo ajustado al contenido -->
        android:layout_height="wrap_content"       <!-- Altura del logo ajustada al contenido -->
        android:layout_marginTop="130dp"           <!-- Margen superior para separar el logo del borde superior -->
        android:gravity="center"                   <!-- Centra el contenido dentro del logo (si lo hubiera) -->
        android:background="@drawable/logoimg"     <!-- Imagen de fondo para el logo, especificada en logoimg -->
        android:layout_gravity="center" />         <!-- Posiciona el logo en el centro del layout -->

    <!-- Botón de Ingresar -->
    <Button
        android:id="@+id/loginButton"              <!-- ID para referenciar el botón en el código Java -->
        android:layout_width="match_parent"        <!-- Ancho del botón ajustado al tamaño del layout (completo) -->
        android:layout_height="wrap_content"       <!-- Altura ajustada al contenido del texto del botón -->
        android:text="Ingresar"                    <!-- Texto que se muestra en el botón -->
        android:textColor="#000000"                <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"           <!-- Color de fondo dorado para el botón -->
        android:textSize="20sp"                    <!-- Tamaño de la fuente en 20sp -->
        android:textStyle="italic"                 <!-- Estilo de fuente en cursiva -->
        android:layout_gravity="center"            <!-- Centra el botón horizontalmente en el layout -->
        android:layout_marginTop="50dp"/>          <!-- Margen superior para separar el botón de la parte superior -->

    <!-- Botón de Registrar -->
    <Button
        android:id="@+id/registroButton"           <!-- ID para referenciar el botón en el código Java -->
        android:layout_width="match_parent"        <!-- Ancho del botón ajustado al tamaño del layout (completo) -->
        android:layout_height="wrap_content"       <!-- Altura ajustada al contenido del texto del botón -->
        android:text="Registrar"                   <!-- Texto que se muestra en el botón -->
        android:layout_marginTop="24sp"            <!-- Margen superior para separar el botón del anterior -->
        android:textColor="#000000"                <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"           <!-- Color de fondo dorado para el botón -->
        android:textSize="20sp"                    <!-- Tamaño de la fuente en 20sp -->
        android:textStyle="italic"                 <!-- Estilo de fuente en cursiva -->
        android:layout_gravity="center"/>          <!-- Centra el botón horizontalmente en el layout -->

</LinearLayout>

#

## Administrador

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"          <!-- Ancho del layout que ocupa todo el ancho de la pantalla -->
    android:layout_height="match_parent"         <!-- Altura del layout que ocupa toda la altura de la pantalla -->
    android:background="@drawable/fondo1">       <!-- Imagen de fondo especificada en fondo1 -->

    <!-- Imagen del logo centrado en la parte superior -->
    <com.google.android.material.textview.MaterialTextView
        android:layout_width="wrap_content"              <!-- Ancho ajustado al contenido -->
        android:layout_height="wrap_content"             <!-- Altura ajustada al contenido -->
        android:layout_marginTop="80dp"                  <!-- Margen superior para separar del borde superior -->
        android:gravity="center"                         <!-- Centrado del contenido dentro de la vista -->
        android:background="@drawable/logoimg"           <!-- Imagen de fondo del logo, especificada en logoimg -->
        app:layout_constraintTop_toTopOf="parent"        <!-- Posición en la parte superior del layout padre -->
        app:layout_constraintStart_toStartOf="parent"    <!-- Posición alineada al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />     <!-- Posición alineada al final del layout padre -->

    <!-- Título "Administrador" centrado debajo del logo -->
    <com.google.android.material.textview.MaterialTextView
        android:id="@+id/titleAdmin"                      <!-- ID para referenciar el título en el código -->
        android:layout_width="wrap_content"              <!-- Ancho ajustado al contenido del texto -->
        android:layout_height="wrap_content"             <!-- Altura ajustada al contenido del texto -->
        android:text=" Administrador "                   <!-- Texto que se mostrará en el título -->
        android:textColor="#000000"                      <!-- Color del texto en negro -->
        android:textSize="30sp"                          <!-- Tamaño de fuente de 30sp -->
        android:textStyle="italic"                       <!-- Estilo de fuente en cursiva -->
        android:background="#FFD700"                     <!-- Fondo dorado detrás del texto -->
        android:layout_marginTop="280dp"                 <!-- Margen superior para separar del logo -->
        app:layout_constraintTop_toTopOf="parent"        <!-- Posición en relación a la parte superior del layout padre -->
        app:layout_constraintStart_toStartOf="parent"    <!-- Alineado al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />     <!-- Alineado al final del layout padre -->

    <!-- Botón para Crear -->
    <com.google.android.material.button.MaterialButton
        android:id="@+id/btnCrear"                        <!-- ID para referenciar el botón en el código -->
        android:layout_width="wrap_content"              <!-- Ancho ajustado al contenido -->
        android:layout_height="wrap_content"             <!-- Altura ajustada al contenido -->
        android:text="CREAR"                             <!-- Texto del botón -->
        android:textColor="#000000"                      <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"                 <!-- Color de fondo dorado -->
        android:textSize="20sp"                          <!-- Tamaño de fuente de 20sp -->
        android:textStyle="italic"                       <!-- Estilo de fuente en cursiva -->
        android:layout_marginTop="24dp"                  <!-- Margen superior para separación con el título -->
        app:layout_constraintTop_toBottomOf="@id/titleAdmin"   <!-- Ubicado debajo del título "Administrador" -->
        app:layout_constraintStart_toStartOf="parent"    <!-- Alineado al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />     <!-- Alineado al final del layout padre -->

    <!-- Botón para Editar -->
    <com.google.android.material.button.MaterialButton
        android:id="@+id/btnEditar"                       <!-- ID para referenciar el botón en el código -->
        android:layout_width="wrap_content"              <!-- Ancho ajustado al contenido -->
        android:layout_height="wrap_content"             <!-- Altura ajustada al contenido -->
        android:text="EDITAR"                            <!-- Texto del botón -->
        android:textColor="#000000"                      <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"                 <!-- Color de fondo dorado -->
        android:textSize="20sp"                          <!-- Tamaño de fuente de 20sp -->
        android:textStyle="italic"                       <!-- Estilo de fuente en cursiva -->
        android:layout_marginTop="16dp"                  <!-- Margen superior para separación con el botón Crear -->
        app:layout_constraintTop_toBottomOf="@id/btnCrear" <!-- Ubicado debajo del botón Crear -->
        app:layout_constraintStart_toStartOf="parent"    <!-- Alineado al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />     <!-- Alineado al final del layout padre -->

    <!-- Botón para Eliminar -->
    <com.google.android.material.button.MaterialButton
        android:id="@+id/btnEliminar"                    <!-- ID para referenciar el botón en el código -->
        android:layout_width="wrap_content"             <!-- Ancho ajustado al contenido -->
        android:layout_height="wrap_content"            <!-- Altura ajustada al contenido -->
        android:text="ELIMINAR"                         <!-- Texto del botón -->
        android:textColor="#000000"                     <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"                <!-- Color de fondo dorado -->
        android:textSize="20sp"                         <!-- Tamaño de fuente de 20sp -->
        android:textStyle="italic"                      <!-- Estilo de fuente en cursiva -->
        android:layout_marginTop="16dp"                 <!-- Margen superior para separación con el botón Editar -->
        app:layout_constraintTop_toBottomOf="@id/btnEditar" <!-- Ubicado debajo del botón Editar -->
        app:layout_constraintStart_toStartOf="parent"   <!-- Alineado al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />    <!-- Alineado al final del layout padre -->

    <!-- Botón para Ver Usuarios -->
    <com.google.android.material.button.MaterialButton
        android:id="@+id/btnVerUsuarios"                 <!-- ID para referenciar el botón en el código -->
        android:layout_width="wrap_content"             <!-- Ancho ajustado al contenido -->
        android:layout_height="wrap_content"            <!-- Altura ajustada al contenido -->
        android:text="VER USUARIOS"                     <!-- Texto del botón -->
        android:textColor="#000000"                     <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"                <!-- Color de fondo dorado -->
        android:textSize="20sp"                         <!-- Tamaño de fuente de 20sp -->
        android:textStyle="italic"                      <!-- Estilo de fuente en cursiva -->
        android:layout_marginTop="24dp"                 <!-- Margen superior para separación con el botón Eliminar -->
        app:layout_constraintTop_toBottomOf="@id/btnEliminar" <!-- Ubicado debajo del botón Eliminar -->
        app:layout_constraintStart_toStartOf="parent"   <!-- Alineado al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />    <!-- Alineado al final del layout padre -->

    <!-- Botón para Volver -->
    <com.google.android.material.button.MaterialButton
        android:id="@+id/btn_volveradministrador"        <!-- ID para referenciar el botón en el código -->
        android:layout_width="wrap_content"             <!-- Ancho ajustado al contenido -->
        android:layout_height="wrap_content"            <!-- Altura ajustada al contenido -->
        android:text="Volver"                           <!-- Texto del botón -->
        android:textColor="#000000"                     <!-- Color del texto en negro -->
        android:backgroundTint="#FFD700"                <!-- Color de fondo dorado -->
        android:textSize="20sp"                         <!-- Tamaño de fuente de 20sp -->
        android:textStyle="italic"                      <!-- Estilo de fuente en cursiva -->
        android:layout_marginTop="24dp"                 <!-- Margen superior para separación con el botón Ver Usuarios -->
        app:layout_constraintTop_toBottomOf="@id/btnVerUsuarios" <!-- Ubicado debajo del botón Ver Usuarios -->
        app:layout_constraintStart_toStartOf="parent"   <!-- Alineado al inicio del layout padre -->
        app:layout_constraintEnd_toEndOf="parent" />    <!-- Alineado al final del layout padre -->

</androidx.constraintlayout.widget.ConstraintLayout>

#

## Crear Usuario Administrador
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:material="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/fondo1">

    <!-- Contenedor principal con orientación vertical para alinear elementos en el centro -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:gravity="center">

        <!-- ScrollView para hacer desplazable el formulario si el contenido supera la pantalla -->
        <ScrollView
            android:layout_width="match_parent"
            android:layout_height="0dp"
            android:layout_weight="1"
            android:fillViewport="true">

            <!-- Contenedor para los campos del formulario con padding para espaciamiento -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="16dp">

                <!-- Campo de texto para ingresar el nombre -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Nombre"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_nombre"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para ingresar el apellido -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Apellido"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_apellido"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para ingresar el rut -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Rut"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_Rut"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para ingresar la calle -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Calle"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_calle"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo para el número de casa o departamento -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Número de casa o departamento"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_numeroCasa"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para la comuna -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Comuna"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_comuna"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para la región -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Región"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_region"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para el teléfono, con input type de teléfono -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Teléfono"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_telefono"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700"
                        android:inputType="phone" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para el email con input type de email -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="CorreoElectronico@gmail.cl"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_correo"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700"
                        android:inputType="textEmailAddress" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para la contraseña -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Contraseña"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_password"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700"
                        android:inputType="textPassword" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Campo de texto para confirmar contraseña -->
                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Confirmar Contraseña"
                    android:textColorHint="#d0d3d4"
                    android:layout_marginBottom="8dp">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/et_confirmPassword"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:textColor="#FFD700"
                        android:inputType="textPassword" />
                </com.google.android.material.textfield.TextInputLayout>

                <!-- Grupo de radio botones para seleccionar el tipo de usuario -->
                <RadioGroup
                    android:id="@+id/rgGrupoTipo"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical">

                    <!-- Opciones de tipo de usuario: Administrador, Usuario, Empresa, Entrenador -->
                    <RadioButton
                        android:id="@+id/rb_administrador"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="Administrador"
                        android:textColor="#d0d3d4"
                        android:gravity="center"
                        android:layout_marginEnd="8dp"
                        android:layout_marginBottom="8dp" />

                    <RadioButton
                        android:id="@+id/rb_usuario"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="Usuario"
                        android:textColor="#d0d3d4"
                        android:gravity="center"
                        android:layout_marginEnd="8dp"
                        android:layout_marginBottom="8dp" />

                    <RadioButton
                        android:id="@+id/rb_empresa"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="Empresa"
                        android:textColor="#d0d3d4"
                        android:gravity="center"
                        android:layout_marginEnd="8dp"
                        android:layout_marginBottom="8dp" />

                    <RadioButton
                        android:id="@+id/rb_entrenador"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="Entrenador"
                        android:textColor="#d0d3d4"
                        android:gravity="center"
                        android:layout_marginEnd="8dp"
                        android:layout_marginBottom="8dp" />
                </RadioGroup>

                <!-- Botón para crear la cuenta -->
                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btn_crear"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="16dp"
                    android:text="Crear cuenta"
                    android:layout_margin="16dp"
                    android:textColor="#000000"
                    android:backgroundTint="#FFD700"
                    android:textSize="20sp"
                    android:textStyle="italic"
                    android:layout_marginStart="8dp"
                    android:layout_marginTop="8dp" />

                <!-- Botón para volver a la pantalla anterior -->
                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btn_volver"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="Volver"
                    android:textColor="#d0d3d4"
                    android:backgroundTint="#111111"
                    android:textSize="20sp"
                    android:textStyle="italic"
                    android:layout_marginStart="8dp"
                    android:layout_marginTop="8dp"
                    android:layout_marginBottom="16dp" />
            </LinearLayout>
        </ScrollView>
    </LinearLayout>
</androidx.constraintlayout.widget.ConstraintLayout>

