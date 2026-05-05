# igor-kod28
import json
import os
from datetime import datetime

class ExpenseManager:
    def __init__(self, filename='expenses.json'):
        self.filename = filename
        self.data = self.load_data()

    def load_data(self):
        if not os.path.exists(self.filename):
            return []
        try:
            with open(self.filename, 'r', encoding='utf-8') as f:
                return json.load(f)
        except (json.JSONDecodeError, FileNotFoundError):
            return []

    def save_data(self):
        with open(self.filename, 'w', encoding='utf-8') as f:
            json.dump(self.data, f, indent=4, ensure_ascii=False)

    def validate_input(self, date_str, amount_str):
        # Проверка даты
        try:
            valid_date = datetime.strptime(date_str, "%d.%m.%Y")
        except ValueError:
            raise ValueError("Ошибка: Дата должна быть в формате ДД.ММ.ГГГГ")
        
        # Проверка суммы
        try:
            amount = float(amount_str)
            if amount <= 0:
                raise ValueError("Ошибка: Сумма должна быть больше нуля")
        except ValueError:
            raise ValueError("Ошибка: Сумма должна быть числом")
        
        return valid_date, amount

    def add_expense(self, date, category, amount):
        self.validate_input(date, amount)
        record = {
            "date": date,
            "category": category,
            "amount": float(amount)
        }
        self.data.append(record)
        self.save_data()

    def get_filtered_data(self, category=None, start_date=None, end_date=None):
        filtered = self.data
        
        if category and category != "Все":
            filtered = [r for r in filtered if r['category'] == category]
            
        if start_date and end_date:
            s_dt = datetime.strptime(start_date, "%d.%m.%Y")
            e_dt = datetime.strptime(end_date, "%d.%m.%Y")
            filtered = [
                r for r in filtered 
                if s_dt <= datetime.strptime(r['date'], "%d.%m.%Y") <= e_dt
            ]
            
        return filtered

    def calculate_total(self, records):
        return sum(r['amount'] for r in records)
