# 🫀 Heartbeat Analyse

[![Python](https://img.shields.io/badge/Python-3.13+-blue.svg)](https://www.python.org/downloads/)
[![uv](https://img.shields.io/badge/uv-package%20manager-purple.svg)](https://github.com/astral-sh/uv)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

&gt; Машинное обучение для анализа аудиозаписей сердцебиения и обнаружения аномалий

![Heartbeat Analysis](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)

---

## 📋 Описание

**Heartbeat Analyse** — система автоматической классификации фонокардиограмм (записей сердцебиения) с использованием методов машинного обучения. Проект решает задачу бинарной классификации (норма vs патология) и предоставляет вероятностную оценку риска.

### 🔑 Ключевые возможности

- **🔊 Обработка аудио:** Загрузка и нормализация WAV-файлов
- **📊 Извлечение признаков:** 19 акустических признаков (временные, частотные, ритмические)
- **🎯 Кластеризация:** 3 алгоритма (K-Means, GMM, Agglomerative)
- **🤖 Классификация:** Random Forest с регуляризацией
- **⚡ Вероятностная оценка:** Комбинированная модель с уровнями риска
- **📈 Визуализация:** Полный EDA с графиками и метриками

---

## 🚀 Быстрый старт

### Предварительные требования

- Python 3.13+
- [uv](https://github.com/astral-sh/uv) — современный менеджер пакетов

### Установка

```bash
# Клонирование репозитория
git clone https://github.com/username/heartbeat-analyse.git
cd heartbeat-analyse

# Создание виртуального окружения и установка зависимостей
uv sync

# Активация окружения
source .venv/bin/activate  # Linux/Mac
# или
.venv\Scripts\activate  # Windows