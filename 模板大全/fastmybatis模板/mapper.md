- 模板名称：mapper
- 文件名称：${context.javaBeanName}Mapper.java
- 模板内容：

```
package ${context.packageName}.dao.mapper;

import com.gitee.fastmybatis.core.mapper.CrudMapper;
import ${context.packageName}.dao.entity.${context.javaBeanName};

/**
 * @author tanghc
 */
public interface ${context.javaBeanName}Mapper extends CrudMapper<${context.javaBeanName}, ${pk.javaTypeBox}> {
	
}
```