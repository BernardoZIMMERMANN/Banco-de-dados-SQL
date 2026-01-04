CREATE DATABASE SistemaBancario;
USE SistemaBancario;

-- Tabela de Endereços
CREATE TABLE Enderecos (
    id_endereco INT AUTO_INCREMENT PRIMARY KEY,
    logradouro VARCHAR(150) NOT NULL,
    numero VARCHAR(10),
    bairro VARCHAR(50),
    cidade VARCHAR(50),
    estado CHAR(2),
    cep VARCHAR(9)
);

-- Tabela de Clientes (Nome e vínculo com endereço)
CREATE TABLE Clientes (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nome_completo VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    email VARCHAR(100),
    id_endereco INT,
    FOREIGN KEY (id_endereco) REFERENCES Enderecos(id_endereco)
);

-- Tabela de Contas Bancárias
CREATE TABLE Contas (
    id_conta INT AUTO_INCREMENT PRIMARY KEY,
    numero_conta VARCHAR(20) UNIQUE NOT NULL,
    tipo_conta ENUM('Corrente', 'Poupanca') DEFAULT 'Corrente',
    saldo DECIMAL(15, 2) DEFAULT 0.00,
    data_abertura TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    id_cliente INT,
    FOREIGN KEY (id_cliente) REFERENCES Clientes(id_cliente)
);

-- 1. Inserir Endereço
INSERT INTO Enderecos (logradouro, numero, bairro, cidade, estado, cep) 
VALUES ('Avenida Paulista', '1000', 'Bela Vista', 'São Paulo', 'SP', '01310-100');

-- 2. Inserir Cliente (Vinculado ao endereço ID 1)
INSERT INTO Clientes (nome_completo, cpf, email, id_endereco) 
VALUES ('João Silva', '123.456.789-00', 'joao.silva@email.com', 1);

-- 3. Inserir Conta (Vinculada ao cliente ID 1)
INSERT INTO Contas (numero_conta, tipo_conta, saldo, id_cliente) 
VALUES ('55443-1', 'Corrente', 1500.50, 1);

SELECT 
    C.nome_completo AS Nome,
    CO.numero_conta AS Conta,
    CO.saldo AS Saldo,
    E.cidade AS Cidade
FROM Clientes C
JOIN Contas CO ON C.id_cliente = CO.id_cliente
JOIN Enderecos E ON C.id_endereco = E.id_endereco;
