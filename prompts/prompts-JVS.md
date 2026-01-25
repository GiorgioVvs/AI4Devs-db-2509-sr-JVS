Actúa como un Arquitecto de Software Senior experto en PostgreSQL y Prisma ORM. Usa context7.

Tengo un proyecto existente con un esquema de base de datos en Prisma. Necesito expandir este esquema para soportar un sistema de seguimiento de candidatos (ATS) completo.

Tu tarea es:

1. **Analizar** el diagrama ERD en formato Mermaid que te proporciono abajo.
2. **Generar el código actualizado para el archivo `schema.prisma`**, integrando las nuevas entidades y relaciones con las ya existentes (si las hubiera) o creando la estructura desde cero si es necesario.
3. **Aplicar buenas prácticas de bases de datos**:
    * **Normalización**: Asegura que las relaciones sean correctas (1:1, 1:N, N:M).
    * **Índices**: Define índices (`@@index`) para columnas que probablemente se usen en búsquedas o filtros frecuentes (ej: `email`, `status`, `company_id`).
    * **Convenciones**: Utiliza las convenciones de nombrado de Prisma (CamelCase para campos, PascalCase para Modelos) y mapea a nombres de tabla en snake_case si es estándar en PostgreSQL (usando `@@map` y `@map`).
    * **Integridad**: Asegura el uso correcto de `OnDelete` (Cascade, SetNull) donde tenga sentido lógico.

**ERD en Mermaid:**

```mermaid
erDiagram
     COMPANY {
         int id PK
         string name
     }
     EMPLOYEE {
         int id PK
         int company_id FK
         string name
         string email
         string role
         boolean is_active
     }
     POSITION {
         int id PK
         int company_id FK
         int interview_flow_id FK
         string title
         text description
         string status
         boolean is_visible
         string location
         text job_description
         text requirements
         text responsibilities
         numeric salary_min
         numeric salary_max
         string employment_type
         text benefits
         text company_description
         date application_deadline
         string contact_info
     }
     INTERVIEW_FLOW {
         int id PK
         string description
     }
     INTERVIEW_STEP {
         int id PK
         int interview_flow_id FK
         int interview_type_id FK
         string name
         int order_index
     }
     INTERVIEW_TYPE {
         int id PK
         string name
         text description
     }
     CANDIDATE {
         int id PK
         string firstName
         string lastName
         string email
         string phone
         string address
     }
     APPLICATION {
         int id PK
         int position_id FK
         int candidate_id FK
         date application_date
         string status
         text notes
     }
     INTERVIEW {
         int id PK
         int application_id FK
         int interview_step_id FK
         int employee_id FK
         date interview_date
         string result
         int score
         text notes
     }

     COMPANY ||--o{ EMPLOYEE : employs
     COMPANY ||--o{ POSITION : offers
     POSITION ||--|| INTERVIEW_FLOW : assigns
     INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
     INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
     POSITION ||--o{ APPLICATION : receives
     CANDIDATE ||--o{ APPLICATION : submits
     APPLICATION ||--o{ INTERVIEW : has
     INTERVIEW ||--|| INTERVIEW_STEP : consists_of
     EMPLOYEE ||--o{ INTERVIEW : conducts
```

Por favor, genera el contenido completo del archivo `schema.prisma`.

