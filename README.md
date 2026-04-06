# modelo-banco-ecommerce
CREATE TABLE cliente (
    id_cliente NUMBER PRIMARY KEY,
    nome VARCHAR2(100),
    email VARCHAR2(100)
);

CREATE TABLE produto (
    id_produto NUMBER PRIMARY KEY,
    nome VARCHAR2(100),
    preco NUMBER
);

CREATE TABLE pedido (
    id_pedido NUMBER PRIMARY KEY,
    id_cliente NUMBER,
    data_pedido DATE,
    FOREIGN KEY (id_cliente) REFERENCES cliente(id_cliente)
);

CREATE TABLE item_pedido (
    id_item NUMBER PRIMARY KEY,
    id_pedido NUMBER,
    id_produto NUMBER,
    quantidade NUMBER,
    FOREIGN KEY (id_pedido) REFERENCES pedido(id_pedido),
    FOREIGN KEY (id_produto) REFERENCES produto(id_produto)
);
