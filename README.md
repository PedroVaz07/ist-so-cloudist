# CloudIST — Sistemas Operativos

Projeto da cadeira **Sistemas Operativos (SO)** da Licenciatura em Engenharia Informática e de Computadores (LEIC-A), Instituto Superior Técnico.

| | |
|---|---|
| **Semestre** | 1.º semestre de 2026/2027 |
| **Data de entrega** | 1.ª parte: 24 de outubro de 2026 |
| **Grupo** | Pedro Sampaio Vaz e João Teixeira |
| **Linguagem** | C (C17, POSIX, pthreads) |

## O que faz

O CloudIST simula o aluguer de máquinas virtuais num centro de dados. Cada "máquina virtual" é um processo com recursos limitados. O programa:

- gere um conjunto de servidores com CPU, RAM e disco, e os tipos de VM registados;
- aceita **reservas** de várias VMs e escolhe os servidores onde as colocar;
- lança as aplicações de cada VM como processos (`fork` + `exec`), com o CPU limitado através do `cpulimit`;
- processa vários ficheiros de comandos `.conf` de uma pasta **em paralelo**, com um conjunto de *threads* de tamanho máximo configurável.

## Sincronização

- `rwlock` para a lista de tipos de VM (muitas leituras, poucas escritas);
- `mutex` para a lista de reservas e o estado das VMs;
- um `mutex` por servidor, para que reservas em servidores diferentes avancem em paralelo;
- ordem fixa de aquisição dos trincos, para evitar interblocagem.

## Compilar e executar

```bash
cd projeto-1
make
./cloudIST <SERVERS> <RAM> <DISK> <CPU> <LOCAL_CORES> [<INPUT_DIR> [<MAX_THREADS>]]
```

Sem `INPUT_DIR`, os comandos são lidos do *standard input*. É preciso ter o `cpulimit` instalado.

O código-base foi fornecido pelo corpo docente. O enunciado está em [`enunciado/enunciado.pdf`](enunciado/enunciado.pdf).
