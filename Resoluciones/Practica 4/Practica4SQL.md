# Ejercicio 1

##

    SELECT user, host FROM mysql.user; Para ver los usuarios de la BD

    1)
    CREATE USER 'appt_user'@'%' IDENTIFIED BY 'appt_user';
    GRANT ALL PRIVILEGES ON appointments.* TO 'appt_user'@'%';


    1)A)

    CREATE USER 'app_select'@'%' IDENTIFIED BY 'appt_select';
    GRANT SELECT ON appointments.* TO 'appt_select'@'%';


    1)B)
    CREATE USER 'appt_update'@'%' IDENTIFIED BY 'appt_update';
    GRANT SELECT, INSERT, UPDATE, DELETE ON appointments.* TO 'appt_update'@'%';


    1)C)
        CREATE USER 'appt_schema'@'%' IDENTIFIED BY 'appt_schema';
        GRANT SELECT, INSERT, UPDATE, DELETE, ALTER, CREATE, DROP, INDEX, REFERENCES ON appointments.* TO 'appt_schema'@'%';
                        // Sin index y References ya me alcanzaba.

    2)

    SELECT pa.patient_id, pa.patient_name
    FROM Patient pa 
    WHERE NOT EXISTS(
            SELECT *
            FROM Appointment app
            WHERE(app.contact_phone <> pa.primary_phone AND pa.id = app.patient_id)
    )    

    
    3)

        CREATE VIEW doctors_per_patients AS 
        SELECT pa.id, doc.id
        FROM Patient pa INNER JOIN Doctor doc 
        ON pa.city = doc.city



   4)A)
                //Todo lo que va en el GROUP BY va obligatoriamente en el SELECT?

        SELECT COUNT(*) AS cantDoctores
        FROM doctors_per_patients
        GROUP BY (patient.id)

        SELECT patient_id, COUNT(doctor_id) as CantDoctores
    

   4)B)

        SELECT p.patient_name
        FROM Patient p
        WHERE p.id NOT EXISTS (
                SELECT dp.patient_id
                FROM doctors_per_patients dp
                WHERE (doctors_per_patients.patient_id = p.id)
        )

                        //Alternativa con LEFT JOIN como funciona? Por qué left y no right?

    4)C)
                                //Obligatorio el COUNT acá?
        SELECT dp.doctor_name, COUNT(dp.doctor_id) AS cantidadComparte
        FROM doctors_per_patients dp 
        GROUP BY (dp.doctor_id)
        HAVING COUNT(dp.doctor_id) > 5
                // En el HAVING poner COUNT(*) estaría mal?

                //Revisar

    5) 
                        //INT es lo mismo que integer?

        CREATE TABLE APPOINTMENTS_PER_PATIENT (
                idApP INT(11) auto_increment primary key,
                patient_id INT(11) not null,
                constraint patient_id foreign key (patient_id),
                count_appointments INT(11),
                last_update DATE,
                user VARCHAR(16)
        )


    
     6)A)

+

        DELIMITER //
        CREATE PROCEDURE incisoA ()
        BEGIN
        
                        //FROM solo desde app y NOW() y el user NO es necesario.
                       
                SELECT p.patient_id, COUNT(*) AS cantEncuentros, NOW() as last_update, SUBSTRING_INDEX(USER(), '@', 1) as usuario
                FROM Patient p INNER JOIN Appointment app 
                ON p.patient_id = app.patient_id
                GROUP BY(app.patient_id)

        END//
        DELIMITER ;
                



     6)B)

        DELIMITER //
        CREATE PROCEDURE incisoA ()
        BEGIN

                DECLARE aux_paid INT;
                DECLARE aux_cantidadEncuentros INT;
                DECLARE aux_update;
                DECLARE aux_usuario;

                DECLARE cursor_ejemplo CURSOR FOR SELECT p.patient_id, COUNT(*) AS cantEncuentros, NOW() as last_update, SUBSTRING_INDEX(USER(), '@', 1) as usuario
                FROM Patient p INNER JOIN Appointment app 
                ON p.patient_id = app.patient_id
                GROUP BY(app.patient_id)
                DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1;
                OPEN cursor_ejemplo;
                loop_cursor : LOOP
                        FETCH NEXT FROM cursor_ejemplo INTO aux_paid,aux_cantidadEncuenros,aux_update,aux_usuario;
                        IF fin = 1 THEN
                                LEAVE loop_cursor;
                        END IF
        END//
        DELIMITER ;


      6)C)

        DELIMITER //
        CREATE PROCEDURE incisoA ()
        BEGIN

                DECLARE aux_paid INT;
                DECLARE aux_cantidadEncuentros INT;
                DECLARE aux_update;
                DECLARE aux_usuario;

                START TRANSACTION 

                DECLARE cursor_ejemplo CURSOR FOR SELECT p.patient_id, COUNT(*) AS cantEncuentros, NOW() as last_update, SUBSTRING_INDEX(USER(), '@', 1) as usuario
                FROM Patient p INNER JOIN Appointment app 
                ON p.patient_id = app.patient_id
                GROUP BY(app.patient_id)
                DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1;
                OPEN cursor_ejemplo;
                loop_cursor : LOOP
                        FETCH NEXT FROM cursor_ejemplo INTO aux_paid,aux_cantidadEncuenros,aux_update,aux_usuario;
                        IF fin = 1 THEN
                                LEAVE loop_cursor;
                        END IF
                        INSERT INTO Appointments_per_patient 
                                                (patient_id, count_appointments, last_update, user)
                        VALUES (aux_paid, aux_cantidadEncuentros, aux_update, aux_usuario);
                END LOOP
                CLOSE cursor_ejemplo;
                
                COMMIT; 
        END//
        DELIMITER ;


7)A) Falso, también se puede ejecutar antes o después de una eliminación o modificación de una tabla.

7)B) Falso, Se define indicando explícitamente la cláusula BEFORE o AFTER y luego el tipo de operación (INSERT,UPDATE,DELETE)

7)C) Verdadero, puede ser a más de una????

7)D) Falso, OLD se puede usar con UPDATE y DELETE, mientras que NEW se puede usar con INSERT y UPDATE.

7)E) Verdadero.


8)

        Osea un trigger puede cambiar los datos de una tabla cuando se inserta en OTRA tabla distinta?

        // Ver si el paciente no tiene appointments registradas, lo tendría que crear. Y también en vez de contar todo, simplemente sumo uno.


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


9)

        DELIMITER//
        CREATE PROCEDURE ejemplo_2 (IN pa_id INT, IN doc_id INT, IN appointment_duration INT, IN contact_phone VARCHAR(20)
                                        IN appointment_address VARCHAR(100), IN medication_name VARCHAR(100))
                
        BEGIN
                DECLARE fecha DATETIME DEFAULT NOW();    

                START TRANSACTION; 

                //appointment
                INSERT INTO Appointment(patient_id,appointment_date,appointment_duration, contact_phone, observations,
                                                payment_card)
                VALUES(pa_id,fecha, appointment_duration, contact_phone,NULL,NULL);


                //medicalReview
                INSERT INTO medical_review(patient_id, appointment_date, doctor_id)
                VALUES(pa_id,fecha,doc_id)


                //prescribed_medication
                INSERT INTO prescribed_medication(patient_id, appointment_date, medication_name)
                VALUES(pa_id,fecha,medication_name);

                
                COMMIT;

                END//
                DELIMITER ;


10)

        CALL ejemplo_2(
        10004427,           
        1003,               
        30,                 
        '+54 15 2913 9963', 
        'Hospital Italiano',
        'Paracetamol'       
        );




