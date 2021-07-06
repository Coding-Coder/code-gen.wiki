- 模板名称：service
- 文件名称：${context.javaBeanName}Service.java
- 模板内容：

```
package ${context.packageName}.mapper;

import ${context.packageName}.common.support.BaseService;
import ${context.packageName}.dao.entity.${context.javaBeanName};
import ${context.packageName}.dao.mapper.${context.javaBeanName}Mapper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

/**
 * @author tanghc
 */
@Service
public class ${context.javaBeanName}Service extends BaseService<${context.javaBeanName}, ${context.javaBeanName}Mapper> {

}
```