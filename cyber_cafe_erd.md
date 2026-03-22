```mermaid
  erDiagram
    Login { 
      string username 
      string password 
      string last_login 
    }
    User { 
      string user_id 
      string name 
      string email 
      string phone_number 
    }
    Roles { 
      string role_id 
      string role_name 
    }
    Permission { 
      string permission_id 
      string permission_name 
    }
    Computer { 
      string computer_id 
      string computer_name 
      string status 
    }
    Computer_Session { 
      string session_id 
      string computer_id 
      string user_id 
      string start_time 
      string end_time 
    }
    Charges { 
      string charge_id 
      string session_id 
      float amount 
      string charge_date 
    }
    Payments { 
      string payment_id 
      string charge_id 
      string payment_date 
      float amount 
    }
    Maintenance { 
      string maintenance_id 
      string computer_id 
      string maintenance_date 
      string description 
    }

    Login ||--|| User : "has"
    User ||--|| Roles : "assigned"
    Roles ||--|{ Permission : "grants"
    Computer ||--|{ Computer_Session : "used in"
    User ||--|{ Computer_Session : "creates"
    Computer_Session }|--|| Charges : "generates"
    Charges ||--|| Payments : "paid by"
    Computer ||--|{ Maintenance : "undergoes"
```