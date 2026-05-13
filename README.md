# TaskFlow-Sistema-de-Gerenciamento-de-Tarefas
Projeto desenvolvido para a disciplina de Engenharia de Software Empresa fictícia: TechFlow Solutions | Cliente: Startup de Logística
Objetivo
Desenvolver um sistema web básico de gerenciamento de tarefas baseado em metodologias ágeis, permitindo ao time de logística acompanhar o fluxo de trabalho em tempo real, priorizar tarefas críticas e monitorar o desempenho da equipe.

Escopo Inicial

CRUD completo de tarefas (criar, listar, atualizar, deletar)
Priorização de tarefas (Alta, Média, Baixa)
Status de tarefas (Pendente, Em Progresso, Concluída)
Testes automatizados com Pytest
Pipeline de CI/CD com GitHub Actions


Mudança de Escopo
Data da mudança: Sprint 2
Justificativa: Durante a Sprint Review, o cliente (startup de logística) solicitou a adição de um sistema de filtragem por responsável, para que cada membro da equipe pudesse visualizar apenas suas próprias tarefas. Essa funcionalidade foi considerada crítica para a operação diária e foi incorporada ao backlog com alta prioridade.
Impacto: Foi adicionado o campo responsavel ao modelo de tarefas, com novo endpoint de busca por responsável. O Kanban foi atualizado com os novos cards.

Metodologia
Kanban + elementos do Scrum:

Sprints de 1 semana
Quadro Kanban com colunas: To Do, In Progress, Done
Revisão ao final de cada sprint
Commits semânticos para rastreabilidade


Como Executar
Pré-requisitos

Python 3.9+
pip


Instalação
# Clone o repositório
git clone https://github.com/estwlamaia/taskflow.git
cd taskflow

# Instale as dependências
pip install -r requirements.txt

# Execute o sistema
python src/app.py

Estrutura de Diretórios
taskflow/
├── src/
│   ├── app.py          # Aplicação principal
│   ├── models.py       # Modelos de dados
│   └── crud.py         # Operações CRUD
├── tests/
│   └── test_crud.py    # Testes automatizados
├── docs/
│   └── diagramas/      # Diagramas UML
├── .github/
│   └── workflows/
│       └── ci.yml      # Pipeline GitHub Actions
├── requirements.txt
└── README.md

CODIGO 
# models.py — Modelos de dados do TaskFlow

from dataclasses import dataclass, field
from datetime import datetime
from typing import Optional


# Prioridades disponíveis para uma tarefa
PRIORIDADES = ["Alta", "Media", "Baixa"]

# Status disponíveis para uma tarefa
STATUS = ["Pendente", "Em Progresso", "Concluida"]


@dataclass
class Tarefa:
    """
    Representa uma tarefa no sistema TaskFlow.
    
    Atributos:
        id (int): Identificador único da tarefa
        titulo (str): Título descritivo da tarefa
        descricao (str): Descrição detalhada
        prioridade (str): Nível de prioridade (Alta, Media, Baixa)
        status (str): Status atual (Pendente, Em Progresso, Concluida)
        responsavel (str): Nome do responsável pela tarefa (adicionado na mudança de escopo)
        criado_em (datetime): Data e hora de criação
    """
    id: int
    titulo: str
    descricao: str
    prioridade: str = "Media"
    status: str = "Pendente"
    responsavel: str = "Não atribuído"
    criado_em: datetime = field(default_factory=datetime.now)

    def __post_init__(self):
        """Valida os campos após a inicialização."""
        if self.prioridade not in PRIORIDADES:
            raise ValueError(f"Prioridade inválida. Use: {PRIORIDADES}")
        if self.status not in STATUS:
            raise ValueError(f"Status inválido. Use: {STATUS}")
        if not self.titulo or not self.titulo.strip():
            raise ValueError("O título não pode ser vazio.")

    def to_dict(self) -> dict:
        """Converte a tarefa em dicionário."""
        return {
            "id": self.id,
            "titulo": self.titulo,
            "descricao": self.descricao,
            "prioridade": self.prioridade,
            "status": self.status,
            "responsavel": self.responsavel,
            "criado_em": self.criado_em.strftime("%d/%m/%Y %H:%M"),
        }
        # crud.py — Operações CRUD para gerenciamento de tarefas

from typing import List, Optional
from src.models import Tarefa, PRIORIDADES, STATUS


class GerenciadorTarefas:
    """
    Classe responsável por todas as operações de criação,
    leitura, atualização e exclusão (CRUD) de tarefas.
    """

    def __init__(self):
        """Inicializa o gerenciador com lista vazia e contador de IDs."""
        self._tarefas: List[Tarefa] = []
        self._proximo_id: int = 1

    # ─────────────────────────────────────────────
    # CREATE — Criar nova tarefa
    # ─────────────────────────────────────────────
    def criar_tarefa(
        self,
        titulo: str,
        descricao: str,
        prioridade: str = "Media",
        responsavel: str = "Não atribuído",
    ) -> Tarefa:
        """
        Cria e armazena uma nova tarefa.

        Args:
            titulo: Título da tarefa (obrigatório, não pode ser vazio)
            descricao: Descrição da tarefa
            prioridade: Alta, Media ou Baixa (padrão: Media)
            responsavel: Nome do responsável (padrão: Não atribuído)

        Returns:
            A tarefa criada

        Raises:
            ValueError: Se o título for vazio ou prioridade inválida
        """
        tarefa = Tarefa(
            id=self._proximo_id,
            titulo=titulo,
            descricao=descricao,
            prioridade=prioridade,
            responsavel=responsavel,
        )
        self._tarefas.append(tarefa)
        self._proximo_id += 1
        return tarefa

    # ─────────────────────────────────────────────
    # READ — Leitura de tarefas
    # ─────────────────────────────────────────────
    def listar_tarefas(self) -> List[Tarefa]:
        """Retorna todas as tarefas cadastradas."""
        return list(self._tarefas)

    def buscar_por_id(self, tarefa_id: int) -> Optional[Tarefa]:
        """
        Busca uma tarefa pelo seu ID.

        Args:
            tarefa_id: ID da tarefa

        Returns:
            A tarefa encontrada ou None
        """
        for tarefa in self._tarefas:
            if tarefa.id == tarefa_id:
                return tarefa
        return None

    def buscar_por_responsavel(self, responsavel: str) -> List[Tarefa]:
        """
        Busca tarefas pelo nome do responsável.
        Funcionalidade adicionada na mudança de escopo (Sprint 2).

        Args:
            responsavel: Nome do responsável

        Returns:
            Lista de tarefas do responsável
        """
        return [t for t in self._tarefas if t.responsavel.lower() == responsavel.lower()]

    def buscar_por_status(self, status: str) -> List[Tarefa]:
        """
        Busca tarefas por status.

        Args:
            status: Pendente, Em Progresso ou Concluida

        Returns:
            Lista de tarefas com o status informado
        """
        if status not in STATUS:
            raise ValueError(f"Status inválido. Use: {STATUS}")
        return [t for t in self._tarefas if t.status == status]

    # ─────────────────────────────────────────────
    # UPDATE — Atualizar tarefa existente
    # ─────────────────────────────────────────────
    def atualizar_tarefa(
        self,
        tarefa_id: int,
        titulo: Optional[str] = None,
        descricao: Optional[str] = None,
        prioridade: Optional[str] = None,
        status: Optional[str] = None,
        responsavel: Optional[str] = None,
    ) -> Optional[Tarefa]:
        """
        Atualiza os campos de uma tarefa existente.

        Args:
            tarefa_id: ID da tarefa a atualizar
            Os demais são opcionais; apenas os informados são alterados.

        Returns:
            Tarefa atualizada ou None se não encontrada

        Raises:
            ValueError: Se prioridade ou status informados forem inválidos
        """
        tarefa = self.buscar_por_id(tarefa_id)
        if tarefa is None:
            return None

        if titulo is not None:
            if not titulo.strip():
                raise ValueError("O título não pode ser vazio.")
            tarefa.titulo = titulo

        if descricao is not None:
            tarefa.descricao = descricao

        if prioridade is not None:
            if prioridade not in PRIORIDADES:
                raise ValueError(f"Prioridade inválida. Use: {PRIORIDADES}")
            tarefa.prioridade = prioridade

        if status is not None:
            if status not in STATUS:
                raise ValueError(f"Status inválido. Use: {STATUS}")
            tarefa.status = status

        if responsavel is not None:
            tarefa.responsavel = responsavel

        return tarefa

    # ─────────────────────────────────────────────
    # DELETE — Excluir tarefa
    # ─────────────────────────────────────────────
    def deletar_tarefa(self, tarefa_id: int) -> bool:
        """
        Remove uma tarefa da lista.

        Args:
            tarefa_id: ID da tarefa a remover

        Returns:
            True se removida com sucesso, False se não encontrada
        """
        tarefa = self.buscar_por_id(tarefa_id)
        if tarefa is None:
            return False
        self._tarefas.remove(tarefa)
        return True

    def total_tarefas(self) -> int:
        """Retorna o número total de tarefas cadastradas."""
        return len(self._tarefas)

        # app.py — Aplicação principal do TaskFlow
# Sistema de Gerenciamento de Tarefas — TechFlow Solutions

from src.crud import GerenciadorTarefas


def exibir_menu():
    """Exibe o menu principal do sistema."""
    print("\n" + "=" * 45)
    print("       📋  TASKFLOW — Gestão de Tarefas")
    print("=" * 45)
    print("  1. ➕  Criar nova tarefa")
    print("  2. 📄  Listar todas as tarefas")
    print("  3. 🔍  Buscar tarefa por ID")
    print("  4. 👤  Buscar tarefas por responsável")
    print("  5. ✏️   Atualizar tarefa")
    print("  6. 🗑️   Deletar tarefa")
    print("  0. 🚪  Sair")
    print("=" * 45)


def exibir_tarefa(tarefa):
    """Exibe os detalhes de uma tarefa formatada."""
    d = tarefa.to_dict()
    print(f"\n  ID          : {d['id']}")
    print(f"  Título      : {d['titulo']}")
    print(f"  Descrição   : {d['descricao']}")
    print(f"  Prioridade  : {d['prioridade']}")
    print(f"  Status      : {d['status']}")
    print(f"  Responsável : {d['responsavel']}")
    print(f"  Criado em   : {d['criado_em']}")
    print("  " + "-" * 40)


def main():
    """Função principal — loop do menu interativo."""
    gerenciador = GerenciadorTarefas()
    print("\n✅  Bem-vindo ao TaskFlow!")

    while True:
        exibir_menu()
        opcao = input("  Escolha uma opção: ").strip()

        # ── Criar tarefa ──────────────────────────
        if opcao == "1":
            print("\n── Nova Tarefa ──")
            titulo = input("  Título: ").strip()
            descricao = input("  Descrição: ").strip()
            print("  Prioridade: Alta / Media / Baixa")
            prioridade = input("  Prioridade [Media]: ").strip() or "Media"
            responsavel = input("  Responsável [Não atribuído]: ").strip() or "Não atribuído"
            try:
                t = gerenciador.criar_tarefa(titulo, descricao, prioridade, responsavel)
                print(f"\n  ✅ Tarefa #{t.id} criada com sucesso!")
            except ValueError as e:
                print(f"\n  ❌ Erro: {e}")

        # ── Listar tarefas ────────────────────────
        elif opcao == "2":
            tarefas = gerenciador.listar_tarefas()
            if not tarefas:
                print("\n  ℹ️  Nenhuma tarefa cadastrada.")
            else:
                print(f"\n  📄 {len(tarefas)} tarefa(s) encontrada(s):")
                for t in tarefas:
                    exibir_tarefa(t)

        # ── Buscar por ID ─────────────────────────
        elif opcao == "3":
            try:
                tid = int(input("  ID da tarefa: "))
                t = gerenciador.buscar_por_id(tid)
                if t:
                    exibir_tarefa(t)
                else:
                    print(f"\n  ❌ Tarefa #{tid} não encontrada.")
            except ValueError:
                print("\n  ❌ ID inválido.")

        # ── Buscar por responsável ────────────────
        elif opcao == "4":
            nome = input("  Nome do responsável: ").strip()
            tarefas = gerenciador.buscar_por_responsavel(nome)
            if not tarefas:
                print(f"\n  ℹ️  Nenhuma tarefa para '{nome}'.")
            else:
                print(f"\n  📄 {len(tarefas)} tarefa(s) de '{nome}':")
                for t in tarefas:
                    exibir_tarefa(t)

        # ── Atualizar tarefa ──────────────────────
        elif opcao == "5":
            try:
                tid = int(input("  ID da tarefa a atualizar: "))
                t = gerenciador.buscar_por_id(tid)
                if not t:
                    print(f"\n  ❌ Tarefa #{tid} não encontrada.")
                    continue
                print("  (Deixe em branco para manter o valor atual)")
                novo_titulo = input(f"  Título [{t.titulo}]: ").strip() or None
                novo_status = input(f"  Status [{t.status}] (Pendente/Em Progresso/Concluida): ").strip() or None
                nova_prio = input(f"  Prioridade [{t.prioridade}] (Alta/Media/Baixa): ").strip() or None
                novo_resp = input(f"  Responsável [{t.responsavel}]: ").strip() or None
                gerenciador.atualizar_tarefa(tid, titulo=novo_titulo, status=novo_status,
                                             prioridade=nova_prio, responsavel=novo_resp)
                print(f"\n  ✅ Tarefa #{tid} atualizada!")
            except ValueError as e:
                print(f"\n  ❌ Erro: {e}")

        # ── Deletar tarefa ────────────────────────
        elif opcao == "6":
            try:
                tid = int(input("  ID da tarefa a deletar: "))
                if gerenciador.deletar_tarefa(tid):
                    print(f"\n  ✅ Tarefa #{tid} removida.")
                else:
                    print(f"\n  ❌ Tarefa #{tid} não encontrada.")
            except ValueError:
                print("\n  ❌ ID inválido.")

        # ── Sair ──────────────────────────────────
        elif opcao == "0":
            print("\n  👋 Até logo!\n")
            break

        else:
            print("\n  ⚠️  Opção inválida.")


if __name__ == "__main__":
    main()

    # test_crud.py — Testes automatizados do sistema TaskFlow
# Executar com: pytest tests/ -v

import pytest
import sys
import os

# Garante que o módulo src seja encontrado
sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..")))

from src.crud import GerenciadorTarefas
from src.models import Tarefa


# ─────────────────────────────────────────────────────────────
# FIXTURES — configuração reutilizável entre testes
# ─────────────────────────────────────────────────────────────

@pytest.fixture
def gerenciador():
    """Cria um gerenciador limpo para cada teste."""
    return GerenciadorTarefas()


@pytest.fixture
def gerenciador_com_tarefas(gerenciador):
    """Gerenciador pré-populado com 3 tarefas de exemplo."""
    gerenciador.criar_tarefa("Configurar servidor", "Setup AWS EC2", "Alta", "Ana")
    gerenciador.criar_tarefa("Criar banco de dados", "Modelagem PostgreSQL", "Alta", "Bruno")
    gerenciador.criar_tarefa("Escrever documentação", "Redigir README", "Baixa", "Ana")
    return gerenciador


# ─────────────────────────────────────────────────────────────
# TESTES — CREATE
# ─────────────────────────────────────────────────────────────

class TestCriarTarefa:
    """Testes para a operação de criação de tarefas."""

    def test_criar_tarefa_basica(self, gerenciador):
        """Deve criar uma tarefa com dados válidos."""
        t = gerenciador.criar_tarefa("Minha tarefa", "Descrição da tarefa")
        assert t.id == 1
        assert t.titulo == "Minha tarefa"
        assert t.status == "Pendente"
        assert t.prioridade == "Media"

    def test_criar_tarefa_com_prioridade_alta(self, gerenciador):
        """Deve aceitar prioridade Alta."""
        t = gerenciador.criar_tarefa("Urgente", "Resolver bug crítico", "Alta")
        assert t.prioridade == "Alta"

    def test_criar_tarefa_com_responsavel(self, gerenciador):
        """Deve registrar o responsável corretamente."""
        t = gerenciador.criar_tarefa("Deploy", "Subir em produção", responsavel="Carlos")
        assert t.responsavel == "Carlos"

    def test_criar_tarefa_titulo_vazio_levanta_erro(self, gerenciador):
        """Título vazio deve lançar ValueError."""
        with pytest.raises(ValueError):
            gerenciador.criar_tarefa("", "Descrição")

    def test_criar_tarefa_prioridade_invalida_levanta_erro(self, gerenciador):
        """Prioridade inválida deve lançar ValueError."""
        with pytest.raises(ValueError):
            gerenciador.criar_tarefa("Tarefa", "Desc", prioridade="Urgentíssima")

    def test_ids_sao_sequenciais(self, gerenciador):
        """IDs devem ser gerados sequencialmente."""
        t1 = gerenciador.criar_tarefa("T1", "D1")
        t2 = gerenciador.criar_tarefa("T2", "D2")
        t3 = gerenciador.criar_tarefa("T3", "D3")
        assert [t1.id, t2.id, t3.id] == [1, 2, 3]


# ─────────────────────────────────────────────────────────────
# TESTES — READ
# ─────────────────────────────────────────────────────────────

class TestLerTarefas:
    """Testes para operações de leitura."""

    def test_listar_retorna_todas(self, gerenciador_com_tarefas):
        """Listar deve retornar todas as tarefas criadas."""
        tarefas = gerenciador_com_tarefas.listar_tarefas()
        assert len(tarefas) == 3

    def test_listar_vazia_retorna_lista_vazia(self, gerenciador):
        """Listar sem tarefas deve retornar lista vazia."""
        assert gerenciador.listar_tarefas() == []

    def test_buscar_por_id_existente(self, gerenciador_com_tarefas):
        """Deve retornar a tarefa com ID correto."""
        t = gerenciador_com_tarefas.buscar_por_id(1)
        assert t is not None
        assert t.titulo == "Configurar servidor"

    def test_buscar_por_id_inexistente(self, gerenciador):
        """ID inexistente deve retornar None."""
        assert gerenciador.buscar_por_id(999) is None

    def test_buscar_por_responsavel(self, gerenciador_com_tarefas):
        """Deve retornar somente as tarefas de Ana."""
        tarefas_ana = gerenciador_com_tarefas.buscar_por_responsavel("Ana")
        assert len(tarefas_ana) == 2
        assert all(t.responsavel == "Ana" for t in tarefas_ana)

    def test_buscar_por_responsavel_case_insensitive(self, gerenciador_com_tarefas):
        """Busca por responsável não deve diferenciar maiúsculas."""
        assert len(gerenciador_com_tarefas.buscar_por_responsavel("ana")) == 2

    def test_buscar_por_status(self, gerenciador_com_tarefas):
        """Todas as tarefas novas devem ter status Pendente."""
        pendentes = gerenciador_com_tarefas.buscar_por_status("Pendente")
        assert len(pendentes) == 3

    def test_buscar_por_status_invalido(self, gerenciador):
        """Status inválido deve lançar ValueError."""
        with pytest.raises(ValueError):
            gerenciador.buscar_por_status("Arquivada")


# ─────────────────────────────────────────────────────────────
# TESTES — UPDATE
# ─────────────────────────────────────────────────────────────

class TestAtualizarTarefa:
    """Testes para atualização de tarefas."""

    def test_atualizar_status(self, gerenciador_com_tarefas):
        """Deve atualizar o status corretamente."""
        gerenciador_com_tarefas.atualizar_tarefa(1, status="Em Progresso")
        t = gerenciador_com_tarefas.buscar_por_id(1)
        assert t.status == "Em Progresso"

    def test_atualizar_titulo(self, gerenciador_com_tarefas):
        """Deve atualizar o título."""
        gerenciador_com_tarefas.atualizar_tarefa(2, titulo="Novo título")
        assert gerenciador_com_tarefas.buscar_por_id(2).titulo == "Novo título"

    def test_atualizar_responsavel(self, gerenciador_com_tarefas):
        """Deve atualizar o responsável (feature de mudança de escopo)."""
        gerenciador_com_tarefas.atualizar_tarefa(1, responsavel="Diego")
        assert gerenciador_com_tarefas.buscar_por_id(1).responsavel == "Diego"

    def test_atualizar_id_inexistente_retorna_none(self, gerenciador):
        """Atualizar ID inexistente deve retornar None."""
        resultado = gerenciador.atualizar_tarefa(999, titulo="X")
        assert resultado is None

    def test_atualizar_titulo_vazio_levanta_erro(self, gerenciador_com_tarefas):
        """Título vazio na atualização deve lançar ValueError."""
        with pytest.raises(ValueError):
            gerenciador_com_tarefas.atualizar_tarefa(1, titulo="")


# ─────────────────────────────────────────────────────────────
# TESTES — DELETE
# ─────────────────────────────────────────────────────────────

class TestDeletarTarefa:
    """Testes para exclusão de tarefas."""

    def test_deletar_tarefa_existente(self, gerenciador_com_tarefas):
        """Deve remover a tarefa e retornar True."""
        resultado = gerenciador_com_tarefas.deletar_tarefa(1)
        assert resultado is True
        assert gerenciador_com_tarefas.buscar_por_id(1) is None

    def test_deletar_reduz_total(self, gerenciador_com_tarefas):
        """Deletar deve reduzir o total de tarefas."""
        gerenciador_com_tarefas.deletar_tarefa(1)
        assert gerenciador_com_tarefas.total_tarefas() == 2

    def test_deletar_id_inexistente_retorna_false(self, gerenciador):
        """ID inexistente deve retornar False."""
        assert gerenciador.deletar_tarefa(999) is False

    def test_to_dict_retorna_campos_corretos(self, gerenciador):
        """to_dict deve retornar todos os campos esperados."""
        t = gerenciador.criar_tarefa("Test", "Desc", "Alta", "Maria")
        d = t.to_dict()
        assert set(d.keys()) == {"id", "titulo", "descricao", "prioridade",
                                  "status", "responsavel", "criado_em"}

                                  name: CI — TaskFlow

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  testes:
    name: Executar Testes Automatizados
    runs-on: ubuntu-latest

    steps:
      # 1. Faz checkout do código
      - name: 📥 Checkout do repositório
        uses: actions/checkout@v4

      # 2. Configura o Python
      - name: 🐍 Configurar Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      # 3. Instala dependências
      - name: 📦 Instalar dependências
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # 4. Executa os testes com Pytest e gera relatório
      - name: 🧪 Executar testes com Pytest
        run: |
          pytest tests/ -v --tb=short

      # 5. Valida estilo de código com flake8
      - name: 🔍 Verificar qualidade do código (flake8)
        run: |
          flake8 src/ tests/ --max-line-length=100 --ignore=E501,W503
        continue-on-error: true

        
