import java.lang.*;
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class FoodOrderApp extends JFrame implements ActionListener {
    JLabel welcomeLabel, detailsLabel, userLabel, passwordLabel, imgLabel;
    JTextField userTF;
    JPasswordField passPF;
    JButton loginBtn, signUpBtn;
    JPanel panel;

    public FoodOrderApp() {
        super("Food Vender");
        this.setBounds(400, 120, 1212, 690);
        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        panel = new JPanel();
        panel.setLayout(null);
        panel.setBackground(new Color(50, 50, 50)); // Dark background color

        welcomeLabel = new JLabel("Welcome");
        welcomeLabel.setBounds(200, 100, 200, 50);
        welcomeLabel.setForeground(Color.WHITE);
        welcomeLabel.setFont(new Font("Serif", Font.BOLD, 50));
        panel.add(welcomeLabel);

        detailsLabel = new JLabel("Please Enter Your Details");
        detailsLabel.setBounds(180, 180, 300, 20);
        detailsLabel.setForeground(Color.WHITE);
        detailsLabel.setFont(new Font("Dialog", Font.BOLD, 20));
        panel.add(detailsLabel);

        userLabel = new JLabel("Username");
        userLabel.setBounds(150, 270, 120, 30);
        userLabel.setForeground(Color.WHITE);
        userLabel.setFont(new Font("Dialog", Font.BOLD, 20));
        panel.add(userLabel);

        userTF = new JTextField();
        userTF.setBounds(270, 275, 150, 30);
        panel.add(userTF);

        passwordLabel = new JLabel("Password");
        passwordLabel.setBounds(150, 340, 150, 30);
        passwordLabel.setForeground(Color.WHITE);
        passwordLabel.setFont(new Font("Dialog", Font.BOLD, 20));
        panel.add(passwordLabel);

        passPF = new JPasswordField();
        passPF.setBounds(270, 345, 150, 30);
        panel.add(passPF);

        loginBtn = new JButton("Login");
        loginBtn.setBounds(160, 470, 100, 30);
        loginBtn.setForeground(Color.LIGHT_GRAY);
        loginBtn.setFont(new Font("Dialog", Font.BOLD, 18));
        loginBtn.addActionListener(this);
        panel.add(loginBtn);

        signUpBtn = new JButton("Sign Up");
        signUpBtn.setBounds(330, 470, 105, 30);
        signUpBtn.setForeground(Color.LIGHT_GRAY);
        signUpBtn.setFont(new Font("Dialog", Font.BOLD, 18));
        signUpBtn.addActionListener(this);
        panel.add(signUpBtn);

        imgLabel = new JLabel(new ImageIcon("f1.jpg"));
        imgLabel.setBounds(0, 0, 1200, 665);
        panel.add(imgLabel);

        this.add(panel);
    }

    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == loginBtn) {
            
            System.out.println("Login clicked");
        } else if (e.getSource() == signUpBtn) {
          
            System.out.println("Sign Up clicked");
        }
    }
}
