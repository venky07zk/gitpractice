# ***MAIN METHOD***

***package studentapp;***

***import org.springframework.beans.factory.annotation.Autowired;***

***import org.springframework.boot.SpringApplication;***

***import org.springframework.boot.autoconfigure.SpringBootApplication;***

***import org.springframework.context.ConfigurableApplicationContext;***

***import org.springframework.web.bind.annotation.\*;***



***import java.util.ArrayList;***

***import java.util.List;***



***@SpringBootApplication***

***public class StudentappApplication {***

&#x09;***public static void main(String\[] args) {***

&#x09;	***SpringApplication.run(StudentappApplication.class, args);***



&#x09;***}***





***}***



# ***STUDENT REPOSITORY***

***package studentapp;***

***import org.springframework.data.jpa.repository.JpaRepository;***



***import java.util.List;***



***public interface StudentRepository extends JpaRepository<Student,Integer> {***

&#x20;   ***List<Student> findAllByOrderByNameAsc(String name);***

***}***



# *STUDENT CONTROLLER*

***package studentapp;***



***import org.springframework.beans.factory.annotation.Autowired;***

***import org.springframework.web.bind.annotation.\*;***



***import java.util.ArrayList;***

***import java.util.List;***



***@RestController***

***public class studentController {***

&#x20;   ***@Autowired***

&#x20;   ***StudentsService s;***

&#x20;   ***@GetMapping("/student")***

&#x20;   ***public List<Student> getStudent(){***

&#x20;       ***return s.getdetails();***

&#x20;   ***}***

&#x20;   ***@GetMapping("/student/{id}")***

&#x20;   ***public Student getStudentById(@PathVariable int id) {***

&#x20;       ***return s.getbyid(id);***

&#x20;   ***}***

&#x20;   ***@PostMapping("/student")***

&#x20;   ***public String createStudent(@RequestBody Student s1){***

&#x20;       ***return s.postdetails(s1);***

&#x20;   ***}***

&#x20;   ***@PutMapping("/student")***

&#x20;   ***public String updateStudent(@RequestBody Student s1){***

&#x20;       ***return s.putdetails(s1);***

&#x20;   ***}***

&#x20;   ***@DeleteMapping("/student")***

&#x20;   ***public String delete(){***

&#x20;       ***return s.deletedetailss();***

&#x20;   ***}***

&#x20;   ***@DeleteMapping("/student/{id}")***

&#x20;   ***public String deleteStudent(@PathVariable int id){***

&#x20;       ***return s.deletedetails(id);***

&#x20;   ***}***

&#x20;   ***@GetMapping("student/name/{name}")***

&#x20;   ***public List<Student> getByname(@PathVariable String name)***

&#x20;   ***{***

&#x20;       ***return s.getByName(name);***

&#x20;   ***}***



***}***

# ***STUDENT SERVICE***

***package studentapp;***



***import org.springframework.beans.factory.annotation.Autowired;***

***import org.springframework.stereotype.Service;***

***import org.springframework.web.bind.annotation.\*;***



***import java.util.List;***





***@Service***

***public class StudentsService {***

&#x20;   ***@Autowired***

&#x20;   ***StudentRepository repo;***



&#x20;   ***public List<Student> getdetails(){***

&#x20;       ***return repo.findAll();***

&#x20;   ***}***



&#x20;   ***public Student getbyid(int id)***

&#x20;   ***{***

&#x20;       ***return repo.findById(id).orElse(null);***

&#x20;   ***}***



&#x20;   ***public String postdetails(Student s){***

&#x20;       ***if(s.getName()==null||s.getName().isEmpty())***

&#x20;           ***return "invalid name";***

&#x20;       ***repo.save(s);***

&#x20;       ***return "post completed";***

&#x20;   ***}***



&#x20;   ***public String putdetails( Student s)***

&#x20;   ***{***

&#x20;       ***repo.save(s);***

&#x20;       ***return "putcomplete";***

&#x20;   ***}***



&#x20;   ***public String deletedetailss(){***

&#x20;       ***repo.deleteAll();***

&#x20;       ***return "all deleted";***

&#x20;   ***}***



&#x20;   ***public String deletedetails( int id){***

&#x20;       ***repo.deleteById(id);***

&#x20;       ***return "delete complete";***

&#x20;   ***}***

&#x20;   ***public List<Student> getByName(String name)***

&#x20;   ***{***

&#x20;       ***return repo.findAllByOrderByNameAsc(name);***

&#x20;   ***}***

***}***



# *STUDENT CLASS*

***package studentapp;***



***import org.springframework.stereotype.Component;***

***import org.springframework.beans.factory.annotation.Autowired;***

***import jakarta.persistence.Entity;***

***import jakarta.persistence.Id;***

***@Entity***

***public class Student {***

&#x20;   ***@Id***

&#x20;   ***private int rollno;***

&#x20;   ***private String name;***

&#x20;   ***Student(){***



&#x20;   ***}***

&#x20;   ***Student(int rollno,String name)***

&#x20;   ***{***

&#x20;       ***this.rollno=rollno;***

&#x20;       ***this.name=name;***

&#x20;   ***}***

&#x20;   ***public void setRollno(int rollno) {***

&#x20;       ***this.rollno = rollno;***

&#x20;   ***}***



&#x20;   ***public void setName(String name) {***

&#x20;       ***this.name = name;***

&#x20;   ***}***

&#x20;   ***public void show(){***

&#x20;       ***System.out.println("in student classs");***

&#x20;   ***}***

&#x20;   ***public int getId(){***

&#x20;       ***return rollno;***

&#x20;   ***}***

&#x20;   ***public String getName(){***

&#x20;       ***return name;***

&#x20;   ***}***

***}***



