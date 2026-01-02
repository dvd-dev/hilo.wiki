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

![image](https://github.com/dvd-dev/hilo/assets/108159253/de8276f6-cb20-499e-ad40-66e4daffaee0)

The entities will be created automatically.

# Incorrect Units of Measurement After Creation

It is possible that a unit-of-measurement issue may occur during creation. If this happens, go to the **"Developer Tools"** menu, then to **"Statistics"**.

![image](https://github.com/dvd-dev/hilo/assets/108159253/5abf5852-47f4-4e92-a469-ce3bcd917022)

If needed, click **"Fix"** on the faulty sensors.

![image](https://github.com/dvd-dev/hilo/assets/108159253/8c616ef3-9746-403c-97b6-9658ad577c3c)

# Displaying Statistics in the Energy Dashboard

Next, to configure the Energy dashboard, go to **Settings**, then **Dashboards**, and finally **Energy**.

![image](https://github.com/dvd-dev/hilo/assets/108159253/22ac3cd3-251a-495b-bd4b-2cd1668b9b8d)
![image](https://github.com/dvd-dev/hilo/assets/108159253/49d2d392-ba8d-454a-9748-5e481d7aed8d)

To add your home’s electricity consumption, use the following two sensors (meter or lightning icon depending on the version):

![image](https://github.com/dvd-dev/hilo/assets/108159253/444e1181-abd2-43c9-bedc-b1b8b556279a)

# Using Cost Sensors

For each of the two sensors below:

![image](https://github.com/dvd-dev/hilo/assets/108159253/444e1181-abd2-43c9-bedc-b1b8b556279a)

Click the **pencil icon** next to them.

For the `hilo_energy_total_daily low` sensor, select the following **rate** sensor:

![image](https://github.com/dvd-dev/hilo/assets/108159253/013579b0-c80a-40e1-a2c5-3401107b19e4)

For the `hilo_energy_total_daily medium` sensor, select the following **rate** sensor:

![image](https://github.com/dvd-dev/hilo/assets/108159253/87aed173-4bfe-4553-8174-d59ba571618f)

It is currently **not possible to include network access fees** at this time.
