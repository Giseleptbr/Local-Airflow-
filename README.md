# Local-Airflow

Local Airflow

Ambiente local do Apache Airflow com uma DAG simples de exemplo.

Instalação
python3 -m venv airflow-env
source airflow-env/bin/activate
pip install "apache-airflow==2.9.3" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.3/constraints-3.11.txt"

Configuração
export AIRFLOW_HOME=~/airflow
airflow db migrate
airflow users create --username admin --firstname Gisele --lastname Silva \
  --role Admin --email gisele@example.com --password admin

Executando
airflow scheduler
airflow webserver


Acesse em: http://localhost:8080

DAG de exemplo

Arquivo: dags/hello_world.py
Executa um simples echo "Hello Airflow!".
