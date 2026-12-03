### JCB! Site View
# Reservation confirmation (reservation_confirmation)

## HTML:
```html
<?php
if (!\function_exists('bookingsToString')) {
	function bookingsToString($value): string
	{
		if (\is_scalar($value) || $value === null) {
			return (string) ($value ?? '');
		}

		if (\is_object($value)) {
			$value = (array) $value;
		}

		if (\is_array($value)) {
			$parts = [];
			foreach ($value as $item) {
				if (\is_scalar($item) && $item !== '') {
					$parts[] = (string) $item;
				}
			}

			return \implode(', ', $parts);
		}

		return '';
	}
}

if (!\function_exists('bookingsEscape')) {
	function bookingsEscape($value): string
	{
		return \htmlspecialchars(bookingsToString($value), \ENT_QUOTES, 'UTF-8');
	}
}

$app     = Factory::getApplication();
$params  = ComponentHelper::getParams('com_bookings');
$langTag = $app->getLanguage()->getTag();
$langKey = 'confirmation_text_' . \strtolower(\substr($langTag, 0, 2));

$confirmationRaw = \trim(bookingsToString($params->get($langKey, '')));
if ($confirmationRaw === '') {
	$confirmationRaw = \trim(bookingsToString($params->get('confirmation_text_it', '')));
}

$confirmationHtml = '';
if ($confirmationRaw !== '') {
	$confirmationHtml = Html::_('content.prepare', $confirmationRaw, '', 'com_bookings.reservation_confirmation');
}

$item = $this->item ?? null;
?>

<div class="com-bookings-confirmation">
	<?php if (!empty($this->toolbar)) : ?>
		<div class="mb-3">
			<?php echo $this->toolbar->render(); ?>
		</div>
	<?php endif; ?>

	<h1><?php echo Text::_('COM_BOOKINGS_RESERVATION_CONFIRMATION_TITLE'); ?></h1>

	<?php if (empty($item) || !\is_object($item)) : ?>
		<div class="alert alert-warning">
			<?php echo Text::_('COM_BOOKINGS_SUMMARY_NO_ITEM'); ?>
		</div>
	<?php else : ?>
		<?php if ($confirmationHtml !== '') : ?>
			<div class="booking-confirmation-text mb-4">
				<?php echo $confirmationHtml; ?>
			</div>
		<?php endif; ?>

		<div class="table-responsive">
			<table class="table table-striped table-bordered">
				<tbody>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_ID_LABEL'); ?></th>
						<td><?php echo (int) ($item->id ?? 0); ?></td>
					</tr>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_ID_CODE_LABEL'); ?></th>
						<td><strong><?php echo bookingsEscape($item->id_code ?? ''); ?></strong></td>
					</tr>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_GROUP_NAME_LABEL'); ?></th>
						<td><?php echo bookingsEscape($item->group_name ?? ''); ?></td>
					</tr>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_RESERVATION_STATUS_LABEL'); ?></th>
						<td><?php echo bookingsEscape($item->reservation_status ?? ''); ?></td>
					</tr>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_DATEFIRSTSTOP_LABEL'); ?></th>
						<td><?php echo bookingsEscape($item->datefirststop ?? ''); ?></td>
					</tr>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_PARTICIPANTS_LABEL'); ?></th>
						<td><?php echo bookingsEscape($item->participants ?? ''); ?></td>
					</tr>
					<tr>
						<th scope="row"><?php echo Text::_('COM_BOOKINGS_FIELD_NOTES_LABEL'); ?></th>
						<td><?php echo \nl2br(bookingsEscape($item->notes ?? '')); ?></td>
					</tr>
				</tbody>
			</table>
		</div>
	<?php endif; ?>
</div>
```

> Deliver dynamic, custom front-end experiences with this reusable Site View crafted for seamless data flow and design flexibility in JCB.

### Used in [Joomla Component Builder](https://www.joomlacomponentbuilder.com) - [Source](https://git.vdm.dev/joomla/Component-Builder) - [Mirror](https://github.com/vdm-io/Joomla-Component-Builder) - [Download](https://git.vdm.dev/joomla/pkg-component-builder/releases)

---
[![Joomla Volunteer Portal](https://img.shields.io/badge/-Joomla-gold?logo=joomla)](https://volunteers.joomla.org/joomlers/1396-llewellyn-van-der-merwe "Join Llewellyn on the Joomla Volunteer Portal: Shaping the Future Together!") [![GitHub](https://img.shields.io/badge/-Git-181717?logo=git)](https://github.com/joomengine "Build premium Joomla extensions with JoomEngine on GitHub: Help us raise Joomla extension standards!") [![Octoleo](https://img.shields.io/badge/-Octoleo-black?logo=linux)](https://git.vdm.dev/octoleo "--quiet") [![Llewellyn](https://img.shields.io/badge/-Llewellyn-ffffff?logo=gitea)](https://git.vdm.dev/Llewellyn "Collaborate and Innovate with Llewellyn on Git: Building a Better Code Future!") [![Telegram](https://img.shields.io/badge/-Telegram-blue?logo=telegram)](https://t.me/Joomla_component_builder "Join Llewellyn and the Community on Telegram: Building Joomla Components Together!") [![Mastodon](https://img.shields.io/badge/-Mastodon-9e9eec?logo=mastodon)](https://joomla.social/@llewellyn "Connect and Engage with Llewellyn on Joomla Social: Empowering Communities, One Post at a Time!") [![X (Twitter)](https://img.shields.io/badge/-X-black?logo=x)](https://x.com/llewellynvdm "Join the Conversation with Llewellyn on X: Where Ideas Take Flight!") [![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github)](https://github.com/Llewellynvdm "Build, Innovate, and Thrive with Llewellyn on GitHub: Turning Ideas into Impact!") [![YouTube](https://img.shields.io/badge/-YouTube-ff0000?logo=youtube)](https://www.youtube.com/@OctoYou "Explore, Learn, and Create with Llewellyn on YouTube: Your Gateway to Inspiration!") [![n8n](https://img.shields.io/badge/-n8n-black?logo=n8n)](https://n8n.io/creators/octoleo "Effortless Automation and Impactful Workflows with Llewellyn on n8n!") [![Docker Hub](https://img.shields.io/badge/-Docker-grey?logo=docker)](https://hub.docker.com/r/octoleo/joomengine "JoomEngine on Docker: Containerize Your Creativity!") [![Open Collective](https://img.shields.io/badge/-Donate-green?logo=opencollective)](https://opencollective.com/joomla-component-builder "Donate towards JCB: Help Llewellyn financially so he can continue developing this great tool!") [![GPG Key](https://img.shields.io/badge/-GPG-blue?logo=gnupg)](https://git.vdm.dev/Llewellyn/gpg "Unlock Trust and Security with Llewellyn's GPG Key: Your Gateway to Verified Connections!")