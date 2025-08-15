import java.util.Random;
import java.util.Scanner;

public class StartupIdeaGenerator {
    public static void main(String[] args) {
        String[] adjectives = {
            "AI-powered", "eco-friendly", "blockchain-based", "cloud-driven",
            "minimalist", "hyper-personalized", "subscription-based", "crowdsourced"
        };

        String[] products = {
            "coffee machine", "fitness app", "delivery service", "note-taking tool",
            "gaming console", "language learning platform", "music streaming app", "smart fridge"
        };

        String[] audiences = {
            "for students", "for busy parents", "for remote workers", "for gamers",
            "for travelers", "for small businesses", "for pet owners", "for freelancers"
        };

        Random rand = new Random();
        Scanner scanner = new Scanner(System.in);

        System.out.println("=== Random Startup Idea Generator ===");

        while (true) {
            System.out.print("\nPress ENTER to generate a startup idea or type 'exit' to quit: ");
            String input = scanner.nextLine();

            if (input.equalsIgnoreCase("exit")) break;

            String idea = adjectives[rand.nextInt(adjectives.length)] + " " +
                          products[rand.nextInt(products.length)] + " " +
                          audiences[rand.nextInt(audiences.length)];

            System.out.println("💡 Startup Idea: " + idea);
        }

        System.out.println("Thanks for brainstorming!");
    }
}
