<h2 align="center">
    <a href="https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin">
    🎓 Faculty of Information Technology (DaiNam University)
    </a>
</h2>
<h2 align="center">
   TẠO CHATROOM SỬ DỤNG UDP MULTICAST
</h2>
<div align="center">
    <p align="center">
        <img src="https://github.com/user-attachments/assets/ee72b1c4-04c7-4e4b-8d7a-8cf16932804a"width="170" />
        <img src="https://github.com/user-attachments/assets/1459f5bf-7fc9-4462-996d-eb1ef7633a97"width="180" />
        <img src="https://github.com/user-attachments/assets/f081d02c-b644-4e87-a40c-fcb8383c2985"width="200" />
    </p>

[![AIoTLab](https://img.shields.io/badge/AIoTLab-green?style=for-the-badge)](https://www.facebook.com/DNUAIoTLab)
[![Faculty of Information Technology](https://img.shields.io/badge/Faculty%20of%20Information%20Technology-blue?style=for-the-badge)](https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin)
[![DaiNam University](https://img.shields.io/badge/DaiNam%20University-orange?style=for-the-badge)](https://dainam.edu.vn)

</div>

## 📖 1. Giới thiệu
Chat Room dùng UDP Multicast là một ứng dụng cho phép nhiều máy tính (hoặc nhiều tiến trình) cùng tham gia vào một “phòng trò chuyện” thông qua cơ chế truyền thông nhóm (multicast).

Trong mô hình này: các Client là các thành viên tham gia phòng chat, có thể gửi tin nhắn đến nhóm và nhận lại tin nhắn từ các thành viên khác.

## Code:( User.java )
package chatmulticast;

public class User {
    private final String username;
    private final String phone;
    private final String password;

    public User(String username, String phone, String password) {
        this.username = username;
        this.phone = phone;
        this.password = password;
    }

    public String getUsername() { return username; }
    public String getPhone() { return phone; }
    public String getPassword() { return password; }

    public String toLine() {
        return username + "\t" + phone + "\t" + password;
    }

    public static User fromLine(String line) {
        if (line == null) return null;
        String[] p = line.split("\t");
        if (p.length < 3) return null;
        return new User(p[0], p[1], p[2]);
    }
}

## ( UserDatabase.java )

package chatmulticast;

import java.io.*;
import java.nio.charset.StandardCharsets;
import java.util.*;

public class UserDatabase {
    private final File file;
    private final Map<String, User> usersByUsername = new HashMap<>();

    public UserDatabase(String filename) {
        this.file = new File(filename);
        load();
    }

    private synchronized void load() {
        usersByUsername.clear();
        if (!file.exists()) return;
        try (BufferedReader r = new BufferedReader(new InputStreamReader(new FileInputStream(file), StandardCharsets.UTF_8))) {
            String line;
            while ((line = r.readLine()) != null) {
                User u = User.fromLine(line);
                if (u != null) usersByUsername.put(u.getUsername(), u);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private synchronized void saveAll() {
        try (BufferedWriter w = new BufferedWriter(new OutputStreamWriter(new FileOutputStream(file, false), StandardCharsets.UTF_8))) {
            for (User u : usersByUsername.values()) {
                w.write(u.toLine());
                w.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    public synchronized boolean usernameExists(String username) {
        return usersByUsername.containsKey(username);
    }

    public synchronized boolean addUser(User user) {
        if (usersByUsername.containsKey(user.getUsername())) return false;
        usersByUsername.put(user.getUsername(), user);
        saveAll();
        return true;
    }

    public synchronized boolean validateLogin(String username, String password) {
        User u = usersByUsername.get(username);
        return u != null && u.getPassword().equals(password);
    }
}

## ( Main )

package chatmulticast;

import javax.swing.*;

public class Main {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(AuthUI::new);
    }
}

## ( AuthUI )

package chatmulticast;

import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;

public class AuthUI {
    private JFrame frame;
    private CardLayout cardLayout;
    private JPanel mainPanel;

    public AuthUI() {
        initUI();
    }

    private void initUI() {
        frame = new JFrame("Chat - Đăng nhập / Đăng ký");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(400, 550);
        frame.setLocationRelativeTo(null);

        cardLayout = new CardLayout();
        mainPanel = new JPanel(cardLayout);

        JPanel loginPanel = createLoginPanel();
        JPanel registerPanel = createRegisterPanel();

        mainPanel.add(loginPanel, "login");
        mainPanel.add(registerPanel, "register");

        frame.add(mainPanel);
        frame.setVisible(true);

        cardLayout.show(mainPanel, "login");
    }

    private JPanel createLoginPanel() {
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBackground(Color.WHITE);

        JLabel title = new JLabel("facebook", SwingConstants.CENTER);
        title.setFont(new Font("Arial", Font.BOLD, 32));
        title.setForeground(new Color(24, 119, 242));

        JPanel formPanel = new JPanel();
        formPanel.setLayout(new BoxLayout(formPanel, BoxLayout.Y_AXIS));
        formPanel.setBackground(Color.WHITE);
        formPanel.setBorder(BorderFactory.createEmptyBorder(20, 40, 20, 40));

        JLabel userLabel = new JLabel("Tên người dùng:");
        JTextField userField = new JTextField();
        styleInput(userField);

        JLabel passLabel = new JLabel("Mật khẩu:");
        JPasswordField passField = new JPasswordField();
        styleInput(passField);

        JButton loginButton = new JButton("Đăng nhập");
        styleButton(loginButton, new Color(24, 119, 242));

        JLabel forgotLabel = new JLabel("Quên mật khẩu?");
        forgotLabel.setForeground(new Color(24, 119, 242));
        forgotLabel.setFont(new Font("Arial", Font.PLAIN, 12));
        forgotLabel.setAlignmentX(Component.CENTER_ALIGNMENT);

        JSeparator separator = new JSeparator();

        JButton registerButton = new JButton("Tạo tài khoản mới");
        styleButton(registerButton, new Color(66, 183, 42));

        // login event
        loginButton.addActionListener(e -> {
            String username = userField.getText().trim();
            if (username.isEmpty()) username = "Người dùng";
            frame.dispose();
            new ChatClientGUI(username); // mở chat
        });

        // chuyển sang đăng ký
        registerButton.addActionListener((ActionEvent e) -> {
            cardLayout.show(mainPanel, "register");
        });

        formPanel.add(userLabel);
        formPanel.add(userField);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(passLabel);
        formPanel.add(passField);
        formPanel.add(Box.createVerticalStrut(15));
        formPanel.add(loginButton);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(forgotLabel);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(separator);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(registerButton);

        panel.add(title, BorderLayout.NORTH);
        panel.add(formPanel, BorderLayout.CENTER);

        return panel;
    }

    private JPanel createRegisterPanel() {
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBackground(Color.WHITE);

        JLabel title = new JLabel("Đăng ký", SwingConstants.CENTER);
        title.setFont(new Font("Arial", Font.BOLD, 28));
        title.setForeground(new Color(24, 119, 242));

        JPanel formPanel = new JPanel();
        formPanel.setLayout(new BoxLayout(formPanel, BoxLayout.Y_AXIS));
        formPanel.setBackground(Color.WHITE);
        formPanel.setBorder(BorderFactory.createEmptyBorder(20, 40, 20, 40));

        JLabel userLabel = new JLabel("Tên người dùng:");
        JTextField userField = new JTextField();
        styleInput(userField);

        JLabel phoneLabel = new JLabel("Số điện thoại:");
        JTextField phoneField = new JTextField();
        styleInput(phoneField);

        JLabel passLabel = new JLabel("Mật khẩu:");
        JPasswordField passField = new JPasswordField();
        styleInput(passField);

        JLabel rePassLabel = new JLabel("Viết lại mật khẩu:");
        JPasswordField rePassField = new JPasswordField();
        styleInput(rePassField);

        JButton registerButton = new JButton("Đăng ký");
        styleButton(registerButton, new Color(24, 119, 242));

        JButton backButton = new JButton("Quay lại Đăng nhập");
        styleButton(backButton, new Color(64, 64, 64));

        // event đăng ký
        registerButton.addActionListener(e -> {
            String phone = phoneField.getText().trim();
            if (!phone.matches("^0\\d{9}$")) {
                JOptionPane.showMessageDialog(frame, "Số điện thoại phải có 10 số và bắt đầu bằng 0!");
                return;
            }
            if (!new String(passField.getPassword()).equals(new String(rePassField.getPassword()))) {
                JOptionPane.showMessageDialog(frame, "Mật khẩu không khớp!");
                return;
            }
            JOptionPane.showMessageDialog(frame, "Bạn đã đăng ký thành công!");
            cardLayout.show(mainPanel, "login");
        });

        backButton.addActionListener((ActionEvent e) -> {
            cardLayout.show(mainPanel, "login");
        });

        formPanel.add(userLabel);
        formPanel.add(userField);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(phoneLabel);
        formPanel.add(phoneField);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(passLabel);
        formPanel.add(passField);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(rePassLabel);
        formPanel.add(rePassField);
        formPanel.add(Box.createVerticalStrut(15));
        formPanel.add(registerButton);
        formPanel.add(Box.createVerticalStrut(10));
        formPanel.add(backButton);

        panel.add(title, BorderLayout.NORTH);
        panel.add(formPanel, BorderLayout.CENTER);

        return panel;
    }

    private void styleInput(JTextField field) {
        field.setPreferredSize(new Dimension(200, 35));
        field.setMaximumSize(new Dimension(Integer.MAX_VALUE, 35));
        field.setBorder(BorderFactory.createLineBorder(Color.LIGHT_GRAY));
    }

    private void styleButton(JButton button, Color bg) {
        button.setBackground(bg);
        button.setForeground(Color.WHITE);
        button.setFocusPainted(false);
        button.setFont(new Font("Arial", Font.BOLD, 14));
        button.setAlignmentX(Component.CENTER_ALIGNMENT);
        button.setMaximumSize(new Dimension(Integer.MAX_VALUE, 40));
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(AuthUI::new);
    }
}

## ( ChatClientGUI.java )

package chatmulticast;

import javax.swing.*;
import javax.swing.border.EmptyBorder;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.ByteArrayOutputStream;
import java.net.*;
import java.nio.charset.StandardCharsets;
import java.text.SimpleDateFormat;
import java.util.Base64;
import java.util.Date;
import java.util.HashSet;
import java.util.Set;
import java.util.UUID;
import javax.imageio.ImageIO;

public class ChatClientGUI {
    private static final String MULTICAST_GROUP = "239.0.0.1";
    private static final int PORT = 5000;

    private JFrame frame;
    private JPanel chatPanel;
    private JScrollPane scrollPane;
    private JTextField inputField;
    private JButton sendButton;
    private JButton sendImageButton;
    private MulticastSocket recvSocket;
    private DatagramSocket sendSocket;
    private InetAddress group;
    private final String username;

    private final Font BASE_FONT;
    private final Font META_FONT;
    private final Font NAME_FONT;

    private final Set<String> displayedMessages = new HashSet<>();

    public ChatClientGUI(String username) {
        this.username = username;

        BASE_FONT = chooseVietnameseFont(Font.PLAIN, 14);
        META_FONT = BASE_FONT.deriveFont(11f);
        NAME_FONT = BASE_FONT.deriveFont(Font.BOLD, 12f);

        UIManager.put("Label.font", BASE_FONT);
        UIManager.put("Button.font", BASE_FONT);
        UIManager.put("TextField.font", BASE_FONT);

        initGUI();
        initNetworking();
        startReceiverThread();
    }

    private static Font chooseVietnameseFont(int style, int size) {
        String[] candidates = {"Segoe UI", "Tahoma", "Arial", "Noto Sans", "DejaVu Sans", "SansSerif"};
        String sample = "Tiếng Việt ăâêôơưđ";
        for (String name : candidates) {
            Font f = new Font(name, style, size);
            if (f.canDisplayUpTo(sample) == -1) return f;
        }
        return new Font("SansSerif", style, size);
    }

    private void initGUI() {
        frame = new JFrame("Messenger Chat - " + username);
        frame.setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
        frame.setSize(500, 600);
        frame.setLayout(new BorderLayout());

        chatPanel = new JPanel();
        chatPanel.setLayout(new BoxLayout(chatPanel, BoxLayout.Y_AXIS));
        chatPanel.setBackground(Color.WHITE);

        scrollPane = new JScrollPane(chatPanel);
        scrollPane.setVerticalScrollBarPolicy(JScrollPane.VERTICAL_SCROLLBAR_AS_NEEDED);
        scrollPane.setHorizontalScrollBarPolicy(JScrollPane.HORIZONTAL_SCROLLBAR_NEVER);

        JPanel inputPanel = new JPanel(new BorderLayout(8, 8));
        inputPanel.setBorder(new EmptyBorder(10, 10, 10, 10));

        inputField = new JTextField();
        inputField.setFont(BASE_FONT);
        inputField.setBorder(new EmptyBorder(8, 10, 8, 10));

        sendButton = new JButton("Send");
        sendButton.setFont(BASE_FONT);
        sendButton.setBackground(new Color(0x0084FF));
        sendButton.setForeground(Color.WHITE);
        sendButton.setFocusPainted(false);
        sendButton.setBorder(BorderFactory.createEmptyBorder(8, 16, 8, 16));

        sendImageButton = new JButton("Photo");
        sendImageButton.setFont(BASE_FONT);
        sendImageButton.setBackground(new Color(0x00AA44));
        sendImageButton.setForeground(Color.WHITE);
        sendImageButton.setFocusPainted(false);
        sendImageButton.setBorder(BorderFactory.createEmptyBorder(8, 16, 8, 16));

        JPanel buttonPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT, 5, 0));
        buttonPanel.setOpaque(false);
        buttonPanel.add(sendImageButton);
        buttonPanel.add(sendButton);

        inputPanel.add(inputField, BorderLayout.CENTER);
        inputPanel.add(buttonPanel, BorderLayout.EAST);

        frame.add(scrollPane, BorderLayout.CENTER);
        frame.add(inputPanel, BorderLayout.SOUTH);

        sendButton.addActionListener(e -> sendMessage());
        inputField.addActionListener(e -> sendMessage());
        sendImageButton.addActionListener(e -> sendImage());

        frame.setVisible(true);
    }

    private void initNetworking() {
        try {
            recvSocket = new MulticastSocket(PORT);
            sendSocket = new DatagramSocket();
            group = InetAddress.getByName(MULTICAST_GROUP);
            recvSocket.joinGroup(group);
        } catch (Exception e) {
            e.printStackTrace();
            JOptionPane.showMessageDialog(null, "Lỗi mạng: " + e.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
        }
    }

    private void startReceiverThread() {
        Thread receiverThread = new Thread(() -> {
            byte[] buffer = new byte[8192];
            while (!Thread.currentThread().isInterrupted()) {
                try {
                    DatagramPacket packet = new DatagramPacket(buffer, buffer.length);
                    recvSocket.receive(packet);
                    String msg = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8);

                    String[] parts = msg.split("\\|", 5);
                    if (parts.length >= 4) {
                        String uuid = parts[0];
                        String sender = parts[1];
                        String time = parts[2];
                        String type = parts[3];
                        String content = parts.length == 5 ? parts[4] : "";

                        synchronized (displayedMessages) {
                            if (displayedMessages.contains(uuid)) continue;
                            displayedMessages.add(uuid);
                        }

                        boolean isMe = sender.equals(username);
                        SwingUtilities.invokeLater(() -> {
                            if ("text".equals(type)) addMessage(sender, content, time, isMe);
                            else if ("image".equals(type)) addImage(sender, content, time, isMe);
                        });
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        }, "recv-thread");
        receiverThread.setDaemon(true);
        receiverThread.start();
    }

    private void sendMessage() {
        String text = inputField.getText().trim();
        if (text.isEmpty()) return;

        try {
            String timestamp = new SimpleDateFormat("HH:mm").format(new Date());
            String uuid = UUID.randomUUID().toString();
            String fullMsg = uuid + "|" + username + "|" + timestamp + "|text|" + text;
            byte[] data = fullMsg.getBytes(StandardCharsets.UTF_8);

            DatagramPacket packet = new DatagramPacket(data, data.length, group, PORT);
            sendSocket.send(packet);

            synchronized (displayedMessages) { displayedMessages.add(uuid); }
            addMessage(username, text, timestamp, true);
            inputField.setText("");
        } catch (Exception e) {
            e.printStackTrace();
            JOptionPane.showMessageDialog(frame, "Gửi thất bại: " + e.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
        }
    }

    private void sendImage() {
        JFileChooser chooser = new JFileChooser();
        int result = chooser.showOpenDialog(frame);
        if (result != JFileChooser.APPROVE_OPTION) return;

        try {
            BufferedImage img = ImageIO.read(chooser.getSelectedFile());
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            ImageIO.write(img, "png", baos);
            String base64 = Base64.getEncoder().encodeToString(baos.toByteArray());

            String timestamp = new SimpleDateFormat("HH:mm").format(new Date());
            String uuid = UUID.randomUUID().toString();
            String fullMsg = uuid + "|" + username + "|" + timestamp + "|image|" + base64;
            byte[] data = fullMsg.getBytes(StandardCharsets.UTF_8);

            DatagramPacket packet = new DatagramPacket(data, data.length, group, PORT);
            sendSocket.send(packet);

            synchronized (displayedMessages) { displayedMessages.add(uuid); }
            addImage(username, base64, timestamp, true);
        } catch (Exception e) {
            e.printStackTrace();
            JOptionPane.showMessageDialog(frame, "Gửi ảnh thất bại: " + e.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
        }
    }

    private void addMessage(String sender, String msg, String time, boolean isMe) {
        JPanel messagePanel = new JPanel();
        messagePanel.setLayout(new BoxLayout(messagePanel, BoxLayout.Y_AXIS));
        messagePanel.setOpaque(false);
        messagePanel.setBorder(new EmptyBorder(4, 8, 4, 8));

        if (!isMe) {
            JLabel nameLabel = new JLabel(sender);
            nameLabel.setFont(NAME_FONT);
            nameLabel.setForeground(new Color(80, 80, 80));
            nameLabel.setAlignmentX(Component.LEFT_ALIGNMENT);
            messagePanel.add(nameLabel);
            messagePanel.add(Box.createVerticalStrut(2));
        }

        JLabel messageLabel = new JLabel("<html><body style='width: 260px;'>" + escapeHtml(msg) + "</body></html>");
        messageLabel.setFont(BASE_FONT);
        messageLabel.setOpaque(true);
        messageLabel.setBackground(isMe ? new Color(0x0084FF) : new Color(0xF0F0F0));
        messageLabel.setForeground(isMe ? Color.WHITE : Color.BLACK);
        messageLabel.setBorder(new EmptyBorder(10, 14, 10, 14));
        messageLabel.setAlignmentX(isMe ? Component.RIGHT_ALIGNMENT : Component.LEFT_ALIGNMENT);

        JLabel timeLabel = new JLabel(time);
        timeLabel.setFont(META_FONT);
        timeLabel.setForeground(Color.GRAY);
        timeLabel.setAlignmentX(isMe ? Component.RIGHT_ALIGNMENT : Component.LEFT_ALIGNMENT);

        messagePanel.add(messageLabel);
        messagePanel.add(Box.createVerticalStrut(3));
        messagePanel.add(timeLabel);

        JPanel wrapper = new JPanel();
        wrapper.setLayout(new BoxLayout(wrapper, BoxLayout.X_AXIS));
        wrapper.setOpaque(false);
        wrapper.setBorder(new EmptyBorder(2, 10, 2, 10));

        if (isMe) { wrapper.add(Box.createHorizontalGlue()); wrapper.add(messagePanel); }
        else { wrapper.add(messagePanel); wrapper.add(Box.createHorizontalGlue()); }

        chatPanel.add(wrapper);
        chatPanel.add(Box.createVerticalStrut(6));
        chatPanel.revalidate();
        chatPanel.repaint();

        SwingUtilities.invokeLater(() ->
            scrollPane.getVerticalScrollBar().setValue(scrollPane.getVerticalScrollBar().getMaximum())
        );
    }

    private void addImage(String sender, String base64, String time, boolean isMe) {
        try {
            byte[] bytes = Base64.getDecoder().decode(base64);
            BufferedImage img = ImageIO.read(new java.io.ByteArrayInputStream(bytes));
            Image scaled = img.getScaledInstance(200, -1, Image.SCALE_SMOOTH);

            JPanel messagePanel = new JPanel();
            messagePanel.setLayout(new BoxLayout(messagePanel, BoxLayout.Y_AXIS));
            messagePanel.setOpaque(false);
            messagePanel.setBorder(new EmptyBorder(4, 8, 4, 8));

            if (!isMe) {
                JLabel nameLabel = new JLabel(sender);
                nameLabel.setFont(NAME_FONT);
                nameLabel.setForeground(new Color(80, 80, 80));
                nameLabel.setAlignmentX(Component.LEFT_ALIGNMENT);
                messagePanel.add(nameLabel);
                messagePanel.add(Box.createVerticalStrut(2));
            }

            JLabel imageLabel = new JLabel(new ImageIcon(scaled));
            imageLabel.setOpaque(true);
            imageLabel.setBorder(BorderFactory.createLineBorder(Color.LIGHT_GRAY,1));
            imageLabel.setAlignmentX(isMe ? Component.RIGHT_ALIGNMENT : Component.LEFT_ALIGNMENT);

            JLabel timeLabel = new JLabel(time);
            timeLabel.setFont(META_FONT);
            timeLabel.setForeground(Color.GRAY);
            timeLabel.setAlignmentX(isMe ? Component.RIGHT_ALIGNMENT : Component.LEFT_ALIGNMENT);

            messagePanel.add(imageLabel);
            messagePanel.add(Box.createVerticalStrut(3));
            messagePanel.add(timeLabel);

            JPanel wrapper = new JPanel();
            wrapper.setLayout(new BoxLayout(wrapper, BoxLayout.X_AXIS));
            wrapper.setOpaque(false);
            wrapper.setBorder(new EmptyBorder(2, 10, 2, 10));

            if (isMe) { wrapper.add(Box.createHorizontalGlue()); wrapper.add(messagePanel); }
            else { wrapper.add(messagePanel); wrapper.add(Box.createHorizontalGlue()); }

            chatPanel.add(wrapper);
            chatPanel.add(Box.createVerticalStrut(6));
            chatPanel.revalidate();
            chatPanel.repaint();

            SwingUtilities.invokeLater(() ->
                scrollPane.getVerticalScrollBar().setValue(scrollPane.getVerticalScrollBar().getMaximum())
            );
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private static String escapeHtml(String s) {
        if (s == null) return "";
        return s.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;").replace("\n", "<br/>");
    }

    public void close() {
        try {
            if (recvSocket != null && !recvSocket.isClosed()) {
                recvSocket.leaveGroup(group);
                recvSocket.close();
            }
        } catch (Exception ignored) {}
        if (sendSocket != null && !sendSocket.isClosed()) sendSocket.close();
    }
}

## 🔧 2. Công nghệ và ngôn ngữ lập trình sử dụng
🔹 Ngôn ngữ lập trình sử dụng

@@ -42,31 +683,49 @@ Project Type: Java Project (trong Eclipse).

## 🚀 3. Hình ảnh các chức năng
<p align="center">
 <img width="476" height="675" alt="image" src="https://github.com/user-attachments/assets/fc97ad33-3b94-4013-834b-da9d14855356"width="150" />

</p>
<p align="center">
  <em>Hình 1: Ảnh giao diện Đăng Nhập và Đăng ký. </em>
</p>
<p align="center">
  <img width="478" height="671" alt="image" src="https://github.com/user-attachments/assets/73357928-3b4b-432a-99eb-598b6c89174b"width="150" />

</p>
<p align="center">
  <em>Hình 2: Ảnh giao diện Đăng Ký. </em>
</p>
<p align="center">
  <img width="471" height="671" alt="image" src="https://github.com/user-attachments/assets/8986d596-e069-47cc-9a74-69f85d12f539"width="150" />

</p>
<p align="center">
  <em>Hình 3: Ảnh giao diện hệ thống cảnh báo lỗi do người dùng nhập sai. </em>
</p>
Khi người dùng nhập đúng và đăng ký thành công, hệ thống sẽ hiện lên: Bạn đã đăng ký thành công!
<p align="center">
 <img width="472" height="670" alt="image" src="https://github.com/user-attachments/assets/124e5d19-cd6d-4144-9f36-18aa8c30f6a9"width="150" />
</p>
<p align="center">
  <em>Hình 4: Ảnh giao diện đăng ký thành công, giao diện hiện lên: Bạn đã đăng ký thành công! </em>
</p>
## 📝 4. Hướng dẫn cài đặt và sử dụng
<p align="center">
<img width="473" height="671" alt="image" src="https://github.com/user-attachments/assets/bc9e18ef-ab8d-4e8c-98c1-5d147ec03dc5"width="150" />
<p align="center">
  <em>Hình 5: Ảnh giao diện sau khi đăng ký thành công, giao diện sẽ quay lại đăng nhập. </em>
<p align="center">
</p>
<p align="center">
<img width="1210" height="738" alt="image" src="https://github.com/user-attachments/assets/edb905ba-6a43-4b43-919d-a58d47c15a24"width="100" />
</p>
<p align="center">
  <em>Hình 6: Ảnh giao diện chính của Chat room sau khi đăng nhập. </em>

## 📝 4. Hướng dẫn cài đặt và sử dụng mở

### 🔧 Yêu cầu hệ thống

   ```bash
   javac src/chatroom/*.java
   ```
**Khởi động main:**
```bash
java src/chatroom.ChatServer
```
- Giao diện server sẽ hiển thị, sẵn sàng nhận kết nối 

**Khởi động ChatClientGui:**
```bash
java UngDungChat_TCP.ChatClientGui

- Nhập đăng ký, sau khi có tài khoản, hệ thống sẽ nhảy qua giao diện đăng nhập,...
- Đăng nhập xong, giao diện sẽ nhảy qua Chat room.
- Nhiều người khác có thể tham gia chat miễn sao người đó có tài khoản đã đăng ký trc đó,..

## Thông tin cá nhân
**Họ và tên**: Nguyễn Tiến Đạt.  
**Lớp**: CNTT 15-03.  
**Email**: tienkdat2003@gmail.com.

© 2025 AIoTLab, Faculty of Information Technology, DaiNam University. All rights reserved.

---
---
