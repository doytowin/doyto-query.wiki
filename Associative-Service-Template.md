## Template API

## Usage
```
@Bean
public AssociativeService<Long, Integer> userAndRoleAssociativeService() {
    return new AssociativeServiceTemplate<>("t_user_and_role", "userId", "roleId", "createUserId");
}
```