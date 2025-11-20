## Diagrama de Classes de Domínio - Revisado
<img width="1080" height="1262" alt="image" src="https://github.com/user-attachments/assets/3546025e-fd94-4281-a8b0-566c824dcf38" />

## MER originado do Mapeamento de Objetos para o Modelo Relacional
<img width="1080" height="543" alt="Captura de Tela 2025-11-20 às 19 04 43" src="https://github.com/user-attachments/assets/5e5e0ff9-f665-4d9e-8f70-901af8172a0f" />


## Script de Construção do Banco de Dados correspondente ao MER
```
-- CRIAÇÃO DO BANCO DE DADOS
-- ===========================================
CREATE DATABASE IF NOT EXISTS ProjetoSoftware;
USE ProjetoSoftware;

-- ===========================================
-- ENTIDADE (SUPERCLASSE)
-- ===========================================
CREATE TABLE Entidade (
    idEntidade INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(200) NOT NULL
);

-- ===========================================
-- LOCALIZACAO E ESPECIALIZAÇÕES
-- ===========================================
CREATE TABLE Localizacao (
    idLocalizacao INT AUTO_INCREMENT PRIMARY KEY,
    idEntidade INT NOT NULL,
    tipo VARCHAR(50) NOT NULL,  -- controla o subtipo
    FOREIGN KEY (idEntidade) REFERENCES Entidade(idEntidade)
);

CREATE TABLE Geografica (
    idLocalizacao INT PRIMARY KEY,
    tipoGeo VARCHAR(50),
    logradouro VARCHAR(200),
    nro VARCHAR(20),
    complemento VARCHAR(100),
    codigoPostal VARCHAR(20),
    cidade VARCHAR(100),
    estado VARCHAR(50),
    pais VARCHAR(50),
    FOREIGN KEY (idLocalizacao) REFERENCES Localizacao(idLocalizacao)
);

CREATE TABLE Fone (
    idLocalizacao INT PRIMARY KEY,
    tipoFone VARCHAR(20),
    nrFone VARCHAR(20),
    FOREIGN KEY (idLocalizacao) REFERENCES Localizacao(idLocalizacao)
);

CREATE TABLE Virtual (
    idLocalizacao INT PRIMARY KEY,
    tipoVirtual VARCHAR(50),
    link VARCHAR(255),
    FOREIGN KEY (idLocalizacao) REFERENCES Localizacao(idLocalizacao)
);


-- ===========================================
-- PESSOA FÍSICA / PESSOA JURÍDICA
-- ===========================================
CREATE TABLE PessoaFisica (
    CPF VARCHAR(20) PRIMARY KEY,
    idEntidade INT NOT NULL,
    FOREIGN KEY (idEntidade) REFERENCES Entidade(idEntidade)
);

CREATE TABLE PessoaJuridica (
    CNPJ VARCHAR(20) PRIMARY KEY,
    idEntidade INT NOT NULL,
    FOREIGN KEY (idEntidade) REFERENCES Entidade(idEntidade)
);

CREATE TABLE CorporateBody (
    idCorporateBody INT AUTO_INCREMENT PRIMARY KEY,
    companyRegister VARCHAR(50),
    legalName VARCHAR(200),
    organizationalName VARCHAR(200),
    countryOfRegistration VARCHAR(100),
    CNPJ VARCHAR(20) NOT NULL,
    FOREIGN KEY (CNPJ) REFERENCES PessoaJuridica(CNPJ)
);


-- ===========================================
-- IDENTIDADE / FORMAÇÃO
-- ===========================================
CREATE TABLE Identidade (
    idIdentidade INT AUTO_INCREMENT PRIMARY KEY,
    sexo VARCHAR(20),
    nivel VARCHAR(50),
    estadoCivil VARCHAR(50),
    CPF VARCHAR(20) NOT NULL,
    FOREIGN KEY (CPF) REFERENCES PessoaFisica(CPF)
);

CREATE TABLE Formacao (
    idFormacao INT AUTO_INCREMENT PRIMARY KEY,
    tipo VARCHAR(50),
    curso VARCHAR(200),
    CPF VARCHAR(20) NOT NULL,
    FOREIGN KEY (CPF) REFERENCES PessoaFisica(CPF)
);


-- ===========================================
-- CANDIDATO / PERFIL / HABILIDADE / INTERESSE / VALIDAÇÃO
-- ===========================================
CREATE TABLE Candidato (
    CPF VARCHAR(20) PRIMARY KEY,
    dataCriacao DATE,
    email VARCHAR(150),
    FOREIGN KEY (CPF) REFERENCES PessoaFisica(CPF)
);

CREATE TABLE Validacao (
    idValidacao INT AUTO_INCREMENT PRIMARY KEY,
    envio DATE,
    link VARCHAR(255),
    status VARCHAR(50),
    CPF VARCHAR(20) NOT NULL UNIQUE,
    FOREIGN KEY (CPF) REFERENCES Candidato(CPF)
);

CREATE TABLE Perfil (
    idPerfil INT AUTO_INCREMENT PRIMARY KEY,
    dataCriacao DATE,
    status VARCHAR(50),
    CPF VARCHAR(20) NOT NULL UNIQUE,
    FOREIGN KEY (CPF) REFERENCES Candidato(CPF)
);

CREATE TABLE Habilidade (
    idHabilidade INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100),
    nivel VARCHAR(50),
    data DATE,
    status VARCHAR(50),
    idPerfil INT NOT NULL,
    FOREIGN KEY (idPerfil) REFERENCES Perfil(idPerfil)
);

CREATE TABLE Interesse (
    idInteresse INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100),
    categoria VARCHAR(100),
    data DATE,
    status VARCHAR(50),
    idPerfil INT NOT NULL,
    FOREIGN KEY (idPerfil) REFERENCES Perfil(idPerfil)
);


-- ===========================================
-- AFILIAÇÃO / CONSENTIMENTO / TERMO
-- ===========================================
CREATE TABLE Afiliacao (
    idAfiliacao INT AUTO_INCREMENT PRIMARY KEY,
    data DATE,
    status VARCHAR(50),
    CPF VARCHAR(20) NOT NULL UNIQUE,
    FOREIGN KEY (CPF) REFERENCES Candidato(CPF)
);

CREATE TABLE Consentimento (
    idConsentimento INT AUTO_INCREMENT PRIMARY KEY,
    data DATE,
    status VARCHAR(50),
    idAfiliacao INT NOT NULL UNIQUE,
    FOREIGN KEY (idAfiliacao) REFERENCES Afiliacao(idAfiliacao)
);

CREATE TABLE Termo (
    idTermo INT AUTO_INCREMENT PRIMARY KEY,
    creationDateTime DATETIME,
    idConsentimento INT NOT NULL UNIQUE,
    FOREIGN KEY (idConsentimento) REFERENCES Consentimento(idConsentimento)
);

CREATE TABLE ItemTermo (
    idItemTermo INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(500)
);

CREATE TABLE ConsentimentoItem (
    idCI INT AUTO_INCREMENT PRIMARY KEY,
    aceite BOOLEAN,
    idConsentimento INT NOT NULL,
    idItemTermo INT NOT NULL,
    FOREIGN KEY (idConsentimento) REFERENCES Consentimento(idConsentimento),
    FOREIGN KEY (idItemTermo) REFERENCES ItemTermo(idItemTermo)
);


-- ===========================================
-- TEMPLATE / ELEMENTOS
-- ===========================================
CREATE TABLE TemplateType (
    idTemplateType INT AUTO_INCREMENT PRIMARY KEY,
    type VARCHAR(100)
);

CREATE TABLE Template (
    idTemplate INT AUTO_INCREMENT PRIMARY KEY,
    statusUpdateDateTime DATETIME,
    status VARCHAR(50),
    creationDateTime DATETIME,
    idTermo INT NOT NULL,
    idTemplateType INT NOT NULL,
    FOREIGN KEY (idTermo) REFERENCES Termo(idTermo),
    FOREIGN KEY (idTemplateType) REFERENCES TemplateType(idTemplateType)
);

CREATE TABLE TypeElementEnum (
    idEnum INT AUTO_INCREMENT PRIMARY KEY,
    label VARCHAR(100)
);

CREATE TABLE typeElement (
    idTypeElement INT AUTO_INCREMENT PRIMARY KEY,
    typeElement VARCHAR(100),
    isObligation BOOLEAN,
    idEnum INT NOT NULL,
    FOREIGN KEY (idEnum) REFERENCES TypeElementEnum(idEnum)
);

CREATE TABLE Element (
    idElement INT AUTO_INCREMENT PRIMARY KEY,
    nameTopic VARCHAR(200),
    nroSequence INT,
    idTemplate INT NOT NULL,
    idTypeElement INT NOT NULL,
    FOREIGN KEY (idTemplate) REFERENCES Template(idTemplate),
    FOREIGN KEY (idTypeElement) REFERENCES typeElement(idTypeElement)
);


-- ===========================================
-- ESPECIALIZAÇÕES DE ELEMENT
-- ===========================================
CREATE TABLE Text (
    idElement INT PRIMARY KEY,
    description VARCHAR(500),
    FOREIGN KEY (idElement) REFERENCES Element(idElement)
);

CREATE TABLE Link (
    idElement INT PRIMARY KEY,
    name VARCHAR(150),
    url VARCHAR(255),
    FOREIGN KEY (idElement) REFERENCES Element(idElement)
);

CREATE TABLE AcceptItem (
    idElement INT PRIMARY KEY,
    isExclusive BOOLEAN,
    description VARCHAR(500),
    value VARCHAR(200),
    FOREIGN KEY (idElement) REFERENCES Element(idElement)
);
```




## Link do vídeo no YouTube
https://youtu.be/yX6zNECtx5k