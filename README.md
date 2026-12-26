
package Test;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.Test;

public class MeetingRoomTest {

    WebDriver driver;

    // Test Case 1: Book available slot
    @Test
    public void bookSlot() {

        driver = new ChromeDriver();

        driver.get(System.getenv("TEST_URL"));

        // Select 09:00 slot
        driver.findElement(By.id("slot-09")).click();

        // Click Reserve
        driver.findElement(By.id("reserve")).click();

        // Check status
        String status = driver.findElement(By.id("status-09")).getText();

        Assert.assertEquals(status, "Reserved by you");

        driver.quit();
    }

    // Test Case 2: Book occupied slot
    @Test
    public void occupiedSlot() {

        driver = new ChromeDriver();

        driver.get(System.getenv("TEST_URL"));

        // Select 10:00 slot
        driver.findElement(By.id("slot-10")).click();

        // Click Reserve
        driver.findElement(By.id("reserve")).click();

        // Check error message
        String msg = driver.findElement(By.id("booking-message")).getText();

        Assert.assertEquals(msg, "Slot unavailable");

        driver.quit();
    }

    // Test Case 3: Cancel reservation
    @Test
    public void cancelSlot() {

        driver = new ChromeDriver();

        driver.get(System.getenv("TEST_URL"));

        // Select 09:00 slot
        driver.findElement(By.id("slot-09")).click();

        // Click Cancel
        driver.findElement(By.id("cancel")).click();

        // Verify status
        String status = driver.findElement(By.id("status-09")).getText();

        Assert.assertEquals(status, "Available");

        driver.quit();
    }

    // Test Case 4: Refresh page
    @Test
    public void refreshPage() {

        driver = new ChromeDriver();

        driver.get(System.getenv("TEST_URL"));

        driver.findElement(By.id("slot-09")).click();

        driver.findElement(By.id("reserve")).click();

        driver.navigate().refresh();

        String status = driver.findElement(By.id("status-09")).getText();

        Assert.assertEquals(status, "Reserved by you");

        driver.quit();
    }
}
