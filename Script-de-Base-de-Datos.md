`CREATE DATABASE UniversidadSalle;

USE UniversidadSalle;

CREATE TABLE TipoPersona
(
	Id INT PRIMARY KEY,
    Nombre VARCHAR(100)
);


CREATE TABLE Persona
(
	Id INT PRIMARY KEY,
    Identificacion VARCHAR(100),
    Nombre VARCHAR(150),    
    Apellido VARCHAR(150),    
    FechaNacimiento DATETIME,
    Genero VARCHAR(25),
    Direccion VARCHAR(100),
    RH VARCHAR(5),
    Telefono NUMERIC(10),
    Correo VARCHAR(100),
    Profesion VARCHAR(150),
    Nacionalidad VARCHAR(150),
    Ciudad VARCHAR(100),
    PersonaContacto VARCHAR(150),
    NumeroPersonaContacto NUMERIC(10),
    EstadoCivil VARCHAR(25),
    Barrio VARCHAR(50),
    TipoDocumento VARCHAR(50),
    Ocupacion VARCHAR(150),
    Localidad VARCHAR(150),
    Estatura DECIMAL(3,2)
);

ALTER TABLE Persona ADD COLUMN IdPersona INT;

ALTER TABLE Persona ADD CONSTRAINT FK_Persona_TipoPersona FOREIGN KEY (IdPersona) REFERENCES TipoPersona(Id);

`