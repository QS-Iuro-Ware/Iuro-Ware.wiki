## Linguagem: Rust

## Licensa: AGPL3

# Dependências de instalação: 

- Compilador de Rust (https://rustup.rs/)

# Como instalar:

- Clone o repositório git e entre na pasta `server`

- Para debug utilize `cargo run`
   - Client de debug fica acessível em `localhost:8080`

- Para deploy utilize `cargo build --release` e copie o binário gerado em `target/release/iuro-server-bin(.exe)?` para o destino (extensão varia dependendo do sistema)
   - Para cross-compilation refira a documentação da linguagem rust
   - Ou utilize `https://github.com/clux/muslrust` caso esteja compilando para GNU/Linux em outra máquina