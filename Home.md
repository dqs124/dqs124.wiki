
package cn.dqs;

/*
 *a、新建Student对象，实现序列化接口
 *b、创建3个Student对象，存放到Map集合中，对Map集合进行序列化，目标文件是：D:\my\io\stu.template
 *c、对源文件D:\my\io\stu.template进行反序列化操作，输出集合元素信息。
 */
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.LinkedHashMap;
import java.util.Map;

import org.junit.Test;

public class Demo3 {

	// 1、 序列化过程:把对象从瞬时状态存储到文件中
	public boolean write(String target, Object obj) {
		// 创建对象输出流
		ObjectOutputStream oos = null;
		try {
			oos = new ObjectOutputStream(new FileOutputStream(target));
			// 写对象到目标数据中
			oos.writeObject(obj);
			return true;
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			// 关闭资源
			if (oos != null)
				try {
					oos.close();
				} catch (IOException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
		}
		return false;
	}

	@Test
	public void testWrite() {
		String target = "D:\\my\\io\\stu.template";
		Student s1 = new Student("Lily", "male", 20);
		Student s2 = new Student("Marry", "male", 22);
		Student s3 = new Student("Dvaid", "male", 23);
		Map<String, Student> map = new LinkedHashMap<>();
		map.put(s1.getName(), s1);
		map.put(s2.getName(), s2);
		map.put(s3.getName(), s3);
		if (write(target, map)) {
			System.out.println("对象写入成功");
		} else {
			System.out.println("对象写入失败");
		}
	}

	// 2、反序列化的过程，把存储在文件中的对象信息读取出来重新构建
	public Object read(String origin) {
		// 创建对象输入流
		ObjectInputStream ois = null;
		try {
			ois = new ObjectInputStream(new FileInputStream(origin));
			// 读取对象信息重构对象
			Object obj = ois.readObject();
			return obj;
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			// 关闭资源
			try {
				if (ois != null)
					ois.close();
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
		return null;
	}

	@Test
	public void testRead() {
		String origin = "D:\\my\\io\\stu.template";
		Object o = read(origin);
		Map<String, Student> map = (Map<String, Student>) o;
		for (String key : map.keySet()) {
			System.out.println(map.get(key));

		}
	}
}
