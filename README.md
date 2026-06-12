import javax.swing.JOptionPane;

public class Main {
    public static void main(String[] args) {
        // Диалоговое окно с полем ввода
        String name = JOptionPane.showInputDialog(null, "Введите ваше имя:", "Ввод имени", JOptionPane.QUESTION_MESSAGE);
        
        // Если пользователь нажал OK и имя не пустое (можно проверить)
        if (name != null && !name.trim().isEmpty()) {
            // Информационное окно с приветствием
            JOptionPane.showMessageDialog(null, "Привет, " + name + "!", "Информация", JOptionPane.INFORMATION_MESSAGE);
        } else if (name != null) {
            // Если имя пустое, показываем сообщение об ошибке
            JOptionPane.showMessageDialog(null, "Имя не может быть пустым.", "Ошибка", JOptionPane.ERROR_MESSAGE);
        }
        // Если нажал Cancel — ничего не делаем
    }
}
