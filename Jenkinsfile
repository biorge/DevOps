// ============================================================
// ЛР4: CI/CD пайплайн (Jenkins + Ansible)
// Репозитории: github.com/biorge/devops_frontend, devops_backend,
//              DevOps-репозиторий с Ansible-проектом из ЛР3
// ============================================================
pipeline {
    agent any

    stages {
        stage('Подготовка окружения') {
            steps {
                // Клонируем DevOps-репозиторий с Ansible-проектом из ЛР3
                // (адреса frontend и backend репозиториев уже заданы
                //  в inventory/stend1/group_vars/all.yml и клонируются сами)
                git branch: 'main', url: 'https://github.com/biorge/devops.git'

                // Пункты 3.2.1 и 3.2.2 из ЛР3: установка Docker и клонирование репозиториев
                // (frontend: devops_frontend, backend: devops_backend)
                ansiblePlaybook(
                    playbook:  'firstPlaybook.yml',
                    inventory: 'inventory/stend1/hosts',
                    tags:      'install_docker,clone_repos',
                    extras:    '-v'
                )
            }
        }

        stage('Запуск приложений') {
            steps {
                // Пункт 3.2.3 из ЛР3: запуск микросервисов через docker-compose
                ansiblePlaybook(
                    playbook:  'firstPlaybook.yml',
                    inventory: 'inventory/stend1/hosts',
                    tags:      'start_services'
                )
            }
        }
    }

    post {
        success {
            echo 'Пайплайн завершён успешно: окружение подготовлено, приложения запущены.'
        }
        failure {
            echo 'Пайплайн завершился с ошибкой — см. Console Output.'
        }
    }
}
