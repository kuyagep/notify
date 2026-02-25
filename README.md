php artisan make:model Office -m
php artisan make:model Employee -m
php artisan make:model PayrollBatch -m
php artisan make:model Payroll -m
php artisan make:model PayrollDeduction -m
php artisan make:model SalaryNotification -m

php artisan make:controller PermissionController
php artisan make:controller RoleController
php artisan make:seeder RolePermissionSeeder

Modules:

- Dashboard
- Office Management
- Employee Management
- Payroll Batch
- Payroll Import
- Notification System
- Reports
- Audit Logs
