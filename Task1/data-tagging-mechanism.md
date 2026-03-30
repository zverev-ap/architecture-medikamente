# Механизм тегирования конфиденциальных данных

## Назначение и цели

Механизм тегирования данных предназначен для:

- **Автоматической идентификации** конфиденциальных данных в системе
- **Применения политик защиты** на основе тегов
- **Отслеживания потоков данных** (Data Lineage)
- **Автоматизации compliance** проверок
- **Контроля доступа** на уровне данных
- **Аудита использования** конфиденциальных данных

---

## Схема тегирования

### Структура тега

Каждый тег представляет собой JSON-объект с обязательными и опциональными полями:

```json
{
  "tag_version": "1.0",
  "data_type": "string",
  "classification": "enum",
  "pii_level": "enum",
  "pii_category": [
    "array"
  ],
  "medical_data": boolean,
  "financial_data": boolean,
  "employee_data": boolean,
  "encryption_required": boolean,
  "encryption_algorithm": "string",
  "anonymization_allowed": boolean,
  "anonymization_method": "string",
  "pseudonymization_required": boolean,
  "tokenization_required": boolean,
  "masking_required": boolean,
  "masking_pattern": "string",
  "access_control": "enum",
  "rbac_roles": [
    "array"
  ],
  "abac_attributes": {},
  "retention_period": "string",
  "ttl_days": number,
  "audit_required": boolean,
  "audit_level": "enum",
  "external_share": boolean,
  "external_share_policy": "string",
  "data_lineage_tracking": boolean,
  "watermarking_required": boolean,
  "export_control": "enum",
  "compliance_tags": [
    "array"
  ],
  "created_at": "datetime",
  "updated_at": "datetime",
  "created_by": "string"
}
```

---

### Описание полей тега

#### Обязательные поля:

| Поле                  | Тип     | Описание                   | Возможные значения                                                     |
|-----------------------|---------|----------------------------|------------------------------------------------------------------------|
| `tag_version`         | string  | Версия схемы тега          | "1.0"                                                                  |
| `data_type`           | string  | Тип данных                 | См. справочник типов                                                   |
| `classification`      | enum    | Уровень конфиденциальности | "public", "internal", "confidential", "confidential_special", "secret" |
| `pii_level`           | enum    | Уровень риска ПДн          | "none", "low", "medium", "high", "critical"                            |
| `encryption_required` | boolean | Требуется ли шифрование    | true/false                                                             |
| `access_control`      | enum    | Модель контроля доступа    | "public", "authenticated", "rbac", "abac", "rbac_strict"               |
| `audit_required`      | boolean | Требуется ли аудит         | true/false                                                             |

#### Опциональные поля:

| Поле                        | Тип     | Описание                    | По умолчанию                             |
|-----------------------------|---------|-----------------------------|------------------------------------------|
| `pii_category`              | array   | Категории ПДн               | []                                       |
| `medical_data`              | boolean | Медицинские данные          | false                                    |
| `financial_data`            | boolean | Финансовые данные           | false                                    |
| `employee_data`             | boolean | Данные сотрудников          | false                                    |
| `encryption_algorithm`      | string  | Алгоритм шифрования         | "AES-256"                                |
| `anonymization_allowed`     | boolean | Можно ли анонимизировать    | false                                    |
| `anonymization_method`      | string  | Метод анонимизации          | null                                     |
| `pseudonymization_required` | boolean | Требуется псевдонимизация   | false                                    |
| `tokenization_required`     | boolean | Требуется токенизация       | false                                    |
| `masking_required`          | boolean | Требуется маскировка        | false                                    |
| `masking_pattern`           | string  | Паттерн маскировки          | null                                     |
| `rbac_roles`                | array   | Роли с доступом             | []                                       |
| `abac_attributes`           | object  | Атрибуты для ABAC           | {}                                       |
| `retention_period`          | string  | Срок хранения               | null                                     |
| `ttl_days`                  | number  | TTL в днях                  | null                                     |
| `audit_level`               | enum    | Уровень аудита              | "basic", "detailed", "full"              |
| `external_share`            | boolean | Можно ли передавать вне     | false                                    |
| `external_share_policy`     | string  | Политика внешней передачи   | null                                     |
| `data_lineage_tracking`     | boolean | Отслеживать ли Data Lineage | true                                     |
| `watermarking_required`     | boolean | Требуется водяной знак      | false                                    |
| `export_control`            | enum    | Контроль экспорта           | "none", "approval_required", "dlp_block" |
| `compliance_tags`           | array   | Теги соответствия           | ["ФЗ-152", "ФЗ-323"]                     |



