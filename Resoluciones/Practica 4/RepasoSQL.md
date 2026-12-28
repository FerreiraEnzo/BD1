##

Parcial 1ra Fecha 2026

1)

    DELIMITER //

    CREATE TRIGGER trg_actualizar_resumen_pozo
    AFTER INSERT ON medicion_monitoreo
    FOR EACH ROW
    BEGIN
        IF NEW.supera_limite = 'T' THEN
            UPDATE resumen_pozo
            SET total_monitoreos     = total_monitoreos + 1,
                anomalias_detectadas = anomalias_detectadas + 1,
                ultima_actualizacion = NOW()
            WHERE id_pozo = NEW.id_pozo;
        ELSE
            UPDATE resumen_pozo
            SET total_monitoreos     = total_monitoreos + 1,
                ultima_actualizacion = NOW()
            WHERE id_pozo = NEW.id_pozo;
        END IF;
    END //

    DELIMITER ;


Solución 2, correcta:


    DELIMITER //

    CREATE TRIGGER ejercicio1
    AFTER INSERT 
    ON Medicion_Monitoreo
    FOR EACH ROW
    BEGIN
        UPDATE Resumen_Pozo 
        SET total_monitoreos = total_monitoreos + 1,
        ultima_actualizacion = NOW()
        WHERE(NEW.id_pozo = Resumen_Pozo.id_pozo);

        IF(NEW.supera_limite = 'T') THEN
            UPDATE Resumen_Pozo 
            SET anomalias_detectadas = anomalias_detectadas + 1
            WHERE (NEW.id_pozo = Resumen_Pozo.id_pozo);
        END IF;
    END//

    DELIMITER ;










Repaso Práctica 4 - SQL


1)

    CREATE USER 'appt_user'@'localhost' IDENTIFIED WITH 'contraseña';

    GRANT ALL PRIVILEGES ON appointments.* TO 'appt_user'@'localhost';



1)A)

    CREATE USER 'appt_select'@'localhost' IDENTIFIED WITH 'contraseña';

    GRANT SELECT ON appointments.* TO 'appt_select'@'localhost';


1)B)

    CREATE USER 'appt_update'@'localhost' IDENTIFIED WITH 'contraseña';

    GRANT SELECT, INSERT, UPDATE, DELETE ON appointments.* TO 'appt_update'@'localhost';


1)C)

    CREATE USER 'appt_schema'@'localhost' IDENTIFIED WITH 'contraseña';

    GRANT ALL PRIVILEGES ON appointments.* TO 'appt_schema'@'localhost';


2)

    SELECT pa.patient_name
    FROM Patient pa 
    WHERE NOT EXISTS (
        SELECT p.patient_id
        FROM Appointment app
        WHERE (app.patient_id = pa.patient_id) AND (app.contact_phone <> pa.primary_phone)
    )


3)

    CREATE VIEW doctors_per_patients AS
    SELECT pa.patient_id, doc.doctor_id 
    FROM Patient pa INNER JOIN Doctor doc
    ON pa.patient_city = doc.doctor_city


4)A)


    SELECT dp.patient_id, COUNT(*) AS cantDoctores
    FROM doctors_per_patients dp    
    GROUP BY (dp.patient_id)


4)B)


    SELECT pa.patient_name
    FROM Patient pa
    WHERE NOT EXISTS (
        SELECT 1
        FROM doctors_per_patients 
        WHERE(pa.patient_id = doctors_per_patients.patient_id)
    )



4)C)

    SELECT dp.doctor_id, COUNT(dp.patient_id) AS cantPacientes
    FROM doctors_per_patients dp
    GROUP BY (dp.doctor_id)
    HAVING COUNT(dp.patient_id) > 5;


6)A)


    DELIMITER //

    CREATE PROCEDURE ejercicio6 ()
    BEGIN
        DECLARE id_patient INT;
        DECLARE total INT;
        DECLARE fin INT DEFAULT 0;

        DECLARE cursor_ej CURSOR FOR SELECT p.patient_id, COUNT(app.appointment_date) AS cantAppointments
        FROM Patient p LEFT JOIN Appointment app 
        ON p.patient_id = app.patient_id
        GROUP BY(p.patient_id); 

        DECLARE EXIT HANDLER FOR SQLEXCEPTION
        BEGIN
            ROLLBACK;
        END;

        DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1;

        START TRANSACTION;

        OPEN cursor_ej;

        loop_cursor : LOOP
            FETCH NEXT FROM cursor_ej INTO id_patient, total;
            IF fin = 1 THEN
                LEAVE loop_cursor;
            END IF;

            INSERT INTO Appointments_per_patient(patient_id, count_appointments, last_update, user)
            VALUES(id_patient, total, NOW(), SUBSTRING_INDEX(USER(), '@', 1));

        END LOOP;
        CLOSE cursor_ej;

        COMMIT;
    END//

    DELIMITER ;



    CALL ejercicio6();




7)A) Falso. Un trigger se puede ejecutar tras una operación de INSERT, UPDATE o DELETE en una tabla.


7)B) Falso. Un trigger puede ejecutarse antes o después de una operación, eso es definido explícitamente por el programador, con la sentencia BEFORE o AFTER.


7)C) Verdadero.



7)D) Falso. Ya que el INSERT utiliza puede utilizar únicamente el NEW, el UPDATE puede utilizar el OLD o el NEW y el DELETE puede utilizar únicamente el OLD.



7)E) Verdadero.



8)

         DELIMITER //
        CREATE TRIGGER trigger_ejemplo
        AFTER INSERT
        ON Appointment FOR EACH ROW
        BEGIN
                IF EXISTS(
                        SELECT 1 
                        FROM Appointments_per_patient app
                        WHERE (app.patient_id = NEW.patient_id)
                ) THEN
                        UPDATE Appointments_per_patient
                        SET count_appointments = count_appointments + 1,
                        last_update = NOW(),
                        user = SUBSTRING_INDEX(USER(), '@', 1)
                        WHERE (patient_id = NEW.patient_id);
                ELSE
                        INSERT INTO Appointments_per_patient (patient_id, count_appointments, last_update, user)
                        VALUES (new.patient_id, 1, now(), SUBSTRING_INDEX(USER(), '@', 1));
                END IF;
        END//
        DELIMITER ;


-------------------------------------------------------------------------------------------------------------------------


Primera Fecha 2026


    DELIMITER //

    CREATE TRIGGER ejercicio1
    AFTER INSERT 
    ON Medicion_Monitoreo
    FOR EACH ROW
    BEGIN
        UPDATE Resumen_Pozo 
        SET total_monitoreos = total_monitoreos + 1,
        ultima_actualizacion = NOW()
        WHERE(NEW.id_pozo = Resumen_Pozo.id_pozo);

        IF(NEW.supera_limite = 'T') THEN
            UPDATE Resumen_Pozo 
            SET anomalias_detectadas = anomalias_detectadas + 1
            WHERE (NEW.id_pozo = Resumen_Pozo.id_pozo);
        END IF;
    END//

    DELIMITER ;





1er Parcial:


    DELIMITER //

    CREATE TRIGGER parcial1
    AFTER INSERT ON Envio
    FOR EACH ROW
    BEGIN
        UPDATE Usuario
        SET puntaje = puntaje + 5
        WHERE(NEW.#usuario = #usuario);
    END//

    DELIMITER ;



2do Parcial:

    
    DELIMITER //

    CREATE PROCEDURE parcial2 (
        IN p_poliza INT,
        IN p_descripcion VARCHAR,
        IN p_taller INT,
        IN p_perito INT,
        IN p_nombre VARCHAR,
        IN p_apellido VARCHAR,
        IN p_evaluacion VARCHAR
    )
    BEGIN

        DECLARE EXIT HANDLER FOR SQLEXCEPTION
        BEGIN
            ROLLBACK;
        END;
        
        START TRANSACTION;
        
        INSERT INTO Perito('#perito', nombre_perito, apellido_perito)
        VALUES(p_perito, p_nombre, p_apellido);

        INSERT INTO Siniestro(fecha_denuncia, descripcion_siniestro, #taller, #poliza)
        VALUES(NOW(),p_descripcion,p_taller,p_poliza);

        INSERT INTO Peritaje(fecha_perijate, '#perito', '#siniestro', evaluacion)
        VALUES(NOW(), p_perito, last_insert_id(), p_evaluacion);

        COMMIT;

    END //

    DELIMITER ;

Otra solución: 

    DELIMITER //

    CREATE PROCEDURE parcial2 (
        IN p_poliza      INT,
        IN p_descripcion VARCHAR(255),
        IN p_taller      INT,
        IN p_perito      INT,
        IN p_nombre      VARCHAR(100),
        IN p_apellido    VARCHAR(100),
        IN p_evaluacion  VARCHAR(255)
    )
    BEGIN
        DECLARE EXIT HANDLER FOR SQLEXCEPTION
        BEGIN
            ROLLBACK;
        END;

    START TRANSACTION;

    IF NOT EXISTS (SELECT 1 FROM perito WHERE perito = p_perito) THEN
        INSERT INTO perito (perito, nombre_perito, apellido_perito)
        VALUES (p_perito, p_nombre, p_apellido);
    END IF;

    INSERT INTO siniestro (fecha_denuncia, descripcion_siniestro, taller, poliza)
    VALUES (NOW(), p_descripcion, p_taller, p_poliza);

    INSERT INTO peritaje (fecha_peritaje, perito, siniestro, evaluacion)
    VALUES (NOW(), p_perito, LAST_INSERT_ID(), p_evaluacion);

    COMMIT;
    END //

    DELIMITER ;



Parcial 3:

    DELIMITER //

    CREATE TRIGGER parcial3
    AFTER INSERT ON Comentario
    FOR EACH ROW
    BEGIN
        UPDATE Actividad
        SET cantidad_comentarios = cantidad_comentarios + 1
        WHERE('NEW.#actividad' = '#actividad');
    END//

    DELIMITER ;



Parcial 5:


    DELIMITER //

    CREATE PROCEDURE nuevo_chofer(
        IN p_dni INT,
        IN p_licencia_desde VARCHAR,
        IN p_licencia_hasta VARCHAR
    )
    BEGIN

        DECLARE n VARCHAR;
        DECLARE t VARCHAR;
        DECLARE d VARCHAR;

        DECLARE EXIT HANDLER FOR SQLEXCEPTION
        BEGIN
            ROLLBACK;
        END;

        START TRANSACTION;

        SELECT d.nombre, d.telefono, d.direccion INTO n,t,d
        FROM Dueño d
        WHERE(d.dni = p_dni);


        INSERT INTO CHOFER(nombre,telefono,direccion,fecha_licencia_desde,fecha_licencia_hasta,dni)
        VALUES(n,t,d,p_licencia_desde,p_licencia_hasta,p_dni);

        COMMIT;

    END//

    DELIMITER ;


Parcial 6:

    DELIMITER //

    CREATE PROCEDURE parcial6(
        IN p_producto INT,
        IN p_cantidad INT,
        IN p_cliente INT
    )

    BEGIN
        DECLARE v_precio FLOAT;
        DECLARE v_stock INT;

        DECLARE EXIT HANDLER FOR SQLEXCEPTION
        BEGIN
            ROLLBACK;
        END;


        START TRANSACTION;

        SELECT pr.stock_actual, pr.precio
        INTO v_stock, v_precio
        FROM Producto pr
        WHERE(pr.#producto = p_producto);

        IF(v_stock >= p_cantidad) THEN
            INSERT INTO VENTA(#cliente, producto, cantidad, monto, #cliente)
            VALUES(p_cliente, p_producto, p_cantidad, p_cantidad * v_precio, p_cliente);

            UPDATE PRODUCTO
            SET stock_actual = stock_actual - p_cantidad
            WHERE(#producto = p_producto);

        END IF;

        COMMIT;

    END//

    DELIMITER ;

    CALL parcial6(10,3,25);







