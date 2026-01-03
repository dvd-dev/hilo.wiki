Below is the **English translation**, formatted in **Markdown** so you can copy-paste it directly back into GitHub.

---

These steps are for a **minimal configuration** and can be adapted to your needs.

# Home Assistant Configuration

First, make sure that the line:

```yaml
utility_meter:
```

is present in your `configuration.yaml` file.

# Important Note

Home Assistant will only offer the ability to add meters that have **already accumulated data**. Meters that are at **0 kWh** will not appear in the list.

# Hilo Integration Configuration

Next, during the initial configuration, check the box **"Generate electricity consumption meters"**.

<img width="241" height="124" alt="image" src="https://github.com/user-attachments/assets/f62c4023-131b-42d3-963f-3f0ab381bbeb" />

The entities will be created automatically.

# Incorrect Units of Measurement After Creation

It is possible that a unit-of-measurement issue may occur during creation. If this happens, go to the **"Developer Tools"** menu, then to **"Statistics"**.

<img width="618" height="110" alt="image" src="https://github.com/user-attachments/assets/8dea8ccb-f6d8-4de2-92d3-a3af9f5f93fd" />

If needed, click **"Fix issue"** on the faulty sensors.

<img width="163" height="46" alt="image" src="https://github.com/user-attachments/assets/456daa67-70b9-41c4-b529-d96a6e2472f6" />

# Displaying Statistics in the Energy Dashboard

Next, to configure the Energy dashboard, go to **Settings**, then **Dashboards**, and finally **Energy**.

<img width="1099" height="813" alt="image" src="https://github.com/user-attachments/assets/d19c93dc-5d99-4d5a-af0b-ab3c31813afa" />

<img width="1076" height="692" alt="image" src="https://github.com/user-attachments/assets/b1a8a2da-e7f9-4a11-beb0-76f567ba5d6d" />

To add your home’s electricity consumption, use the following two sensors (meter or lightning icon depending on the version):

<img width="531" height="356" alt="image" src="https://github.com/user-attachments/assets/7151ee1a-cd77-4c23-bbab-821dbd91b872" />

# Using Cost Sensors

For each of the two sensors below:

![image](https://github.com/dvd-dev/hilo/assets/108159253/444e1181-abd2-43c9-bedc-b1b8b556279a)

Click the **pencil icon** next to them.

For the `hilo_energy_total_daily low` sensor, select the following **rate** sensor:

![image](https://github.com/dvd-dev/hilo/assets/108159253/013579b0-c80a-40e1-a2c5-3401107b19e4)

For the `hilo_energy_total_daily medium` sensor, select the following **rate** sensor:

![image](https://github.com/dvd-dev/hilo/assets/108159253/87aed173-4bfe-4553-8174-d59ba571618f)

It is currently **not possible to include network access fees** at this time.
